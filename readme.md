# Alloyed Branch Predictor (for SimpleScalar)

## Overview

An **alloyed branch predictor** fuses multiple histories—global and per-address (local)—into a *single* prediction structure. Unlike hybrid predictors that choose between separate components, an alloyed predictor *combines* histories (e.g., via concatenation or XOR) to index a common pattern table. This “alloying” leverages both local and global correlation to improve accuracy across diverse branch behaviors.

**This implementation adds an **``** predictor to the SimpleScalar **``** simulator.**

## How it works (high level)

- **Global history (GBHR):** Tracks recent taken/not-taken outcomes globally (shifts left, appending branch outcome). Initialized to all 1s.
- **Per-address BHR (PaBHT):** Tracks history per static branch address (local history, indexed by PC). Each entry initialized to all 1s.
- **Three Pattern History Tables (PHTs):** Three separate tables of 2-bit saturating counters, all initialized to 1 (weakly not-taken):
  - **Global PHT:** Indexed by `PC[i] | GBHR[g]`
  - **Local PHT:** Indexed by `PC[i] | PaBHT[p]`
  - **Mixed PHT:** Indexed by `PC[i] | GBHR[g] | PaBHT[p]`
- **Indexing:** The parameter `i` (PC bits) is computed from the PHT size: `i = c - g - p` where `c = log2(PHT_size)`.
- **Decision:** Each PHT provides a prediction (MSB ≥ 2 means taken). The final prediction is a **majority vote** of the three PHT predictions.
- **Update:** After each branch resolution, all three PHT counters are updated (saturating increment/decrement), and both GBHR and the corresponding PaBHT entry are shifted to include the actual outcome.

## Prerequisites

- **SimpleScalar toolset** (sim-outorder). Example upstream: `simplescalar` repositories on GitHub.
- A C toolchain that builds SimpleScalar on your platform.

## Installation

1. **Install SimpleScalar** (build `sim-outorder` as usual).
2. **Replace files** in the SimpleScalar source tree with the versions from this project:
   - `bpred.c`
   - `bpred.h`
   - `sim-outorder.c`
3. **Rebuild** `sim-outorder`.

After rebuilding, you can choose the alloyed predictor with `-bpred alloy`.

## Usage

Run `sim-outorder` with the new predictor and its configuration:

```bash
./sim-outorder \
  -bpred alloy \
  -bpred:alloy <pht_size> <pabht_size> <p> <g> \
  -bpred:btb <num_sets> <associativity> \
  -bpred:ras <entries> \
  <program> [program-args...]
```

### Parameters

- `<pht_size>`: Entries in EACH Pattern History Table (power of two). There are three PHTs of this size.
- `<pabht_size>`: Entries in the Per-Address BHT table (power of two).
- `<p>`: Number of bits per PaBHT entry (local history width).
- `<g>`: Width of the global history register (GBHR bits).
- `<num_sets>`, `<associativity>`: BTB configuration (existing SimpleScalar options).
- `<entries>`: Return address stack size (existing option).

**Note:** The number of PC bits `i` is automatically computed as `i = log2(pht_size) - g - p`. Ensure `pht_size >= 2^(g+p)`.

### Example

```bash
./sim-outorder \
  -bpred alloy \
  -bpred:alloy 4096 1024 8 12 0 \
  -bpred:btb 512 4 \
  -bpred:ras 8 \
  benchmarks/cc1.alpha -O 2.c
```

In this example: `c = log2(4096) = 12`, so `i = 12 - 8 - 12 = -8`... Wait, this would be invalid!
Corrected example:

```bash
./sim-outorder \
  -bpred alloy \
  -bpred:alloy 4096 1024 6 6 0 \
  -bpred:btb 512 4 \
  -bpred:ras 8 \
  benchmarks/cc1.alpha -O 2.c
```

Here: `c = 12`, `p = 6`, `g = 6`, so `i = 12 - 6 - 6 = 0` (valid, uses no PC bits for indexing).

> **Notes**
>
> - `pht_size` and `pabht_size` must be powers of two (enforced in code).
> - Ensure `pht_size >= 2^(g+p)` so that `i = log2(pht_size) - g - p >= 0`.
> - Choose `g` (global history) and `p` (local history) to match your benchmark's branch correlation characteristics.

## Files changed & implementation summary

### `bpred.h`
Adds the new predictor class, per-predictor state in `bpred_dir_t`, and fields in `bpred_update_t` and `bpred_t` to wire it in.

```c
enum bpred_class {
  BPredComb,                    
  BPred2Level,			
  BPred2bit,			
  BPredTaken,			
  BPredNotTaken,		
  BPredAlloy,       /* <--- We add this */
  BPred_NUM,
  

};
```

We needed a new struct as well which located at the `struct bpred_dir_t()` put it below bimod and two definitions:
```c
struct {
      int g;                    // global history bits
      int p;                    // per-address BHR bits
      int i_bits;               // PC bits (computed from PHT size)
      unsigned int gbhr;
      unsigned int gbhr_mask;

      unsigned int pabht_size;
      int pabht_bits;
      unsigned int *pabht;

      unsigned int pht_size;    // size of EACH PHT
      unsigned char *pht_global;  // PHT indexed by PC[i] | GBHR[g]
      unsigned char *pht_local;   // PHT indexed by PC[i] | PaBHT[p]
      unsigned char *pht_mixed;   // PHT indexed by PC[i] | GBHR[g] | PaBHT[p]
      unsigned int pht_mask;
    } alloy;
    
```

We need to update the dirpred section as well to acomodate for our alloy predictor
```c
struct bpred_t {
  enum bpred_class class;	/* type of predictor */
  struct {
    struct bpred_dir_t *bimod;	  /* first direction predictor */
    struct bpred_dir_t *twolev;	  /* second direction predictor */
    struct bpred_dir_t *meta;	  /* meta predictor */
    struct bpred_dir_t *alloy;   /* alloy predictor */ /* <----- This */
  } dirpred;
```

Lastly we need to add the pattern history table for our predictor in `struct bpred_update_t`:

```c
struct bpred_update_t {
  char *pdir1;		/* direction-1 predictor counter */
  char *pdir2;		/* direction-2 predictor counter */
  char *pmeta;		/* meta predictor counter */
  struct {		/* predicted directions */
    unsigned int ras    : 1;	/* RAS used */
    unsigned int bimod  : 1;    /* bimodal predictor */
    unsigned int twolev : 1;    /* 2-level predictor */
    unsigned int meta   : 1;    /* meta predictor (0..bimod / 1..2lev) */
  } dir;

  // for alloy predictor - pointers to all three PHT counters
  unsigned char *alloy_global;
  unsigned char *alloy_local;
  unsigned char *alloy_mixed;
};
```

--- 

### `bpred.c`
Wires the new class through creation, configuration dumps, lookup, and update. Allocates/initializes PaBHT, PHT, and GBHR; adds printing and stats hooks.


**Create the entry point:**
This is done as follows.  In ```bpred_create```, 
```c
switch (class) { 
  ...

  case BPredAlloy:
  pred->dirpred.alloy = 
    bpred_dir_create(BPredAlloy, l1size, l2size, shift_width, xor);
  break;
  
  ... 
}
```

```c
switch (class) {
  case BPredComb:
  case BPred2Level:
  case BPred2bit:
  case BPredAlloy // <-- this 
    {
      int i;
 ...
```


**Alocator / initializer with the alloy case:**
now we are moving to `bpred_dir_create()` method we add a case for our Alloy predictor:
```c
case BPred2bit:
    if (!l1size || (l1size & (l1size-1)) != 0)
      fatal("2bit table size, `%d', must be non-zero and a power of two", 
	    l1size);
    pred_dir->config.bimod.size = l1size;
    if (!(pred_dir->config.bimod.table =
	  calloc(l1size, sizeof(unsigned char))))
      fatal("cannot allocate 2bit storage");
    /* initialize counters to weakly this-or-that */
    flipflop = 1;
    for (cnt = 0; cnt < l1size; cnt++)
      {
	pred_dir->config.bimod.table[cnt] = flipflop;
	flipflop = 3 - flipflop;
      }

    break;

  case BPredTaken:
  case BPredNotTaken:
    /* no other state */
    break;

    case BPredAlloy: {    // <--- This
  struct bpred_dir_t *d = pred_dir;

  // interpret config parameters
  int pht_size   = l1size;       // from first value after :alloy
  int pabht_size = l2size;       // from second value
  int g          = shift_width;  // from third value (GBHR bits)
  int p          = xor;          // from fourth value (PaBHT bits per entry)

  d->class = BPredAlloy;

  d->config.alloy.g = g;
  d->config.alloy.p = p;

  // compute i_bits from PHT size: c = i + g + p, so i = c - g - p
  int c_bits = 0;
  unsigned int temp = pht_size;
  while (temp > 1) {
    c_bits++;
    temp >>= 1;
  }
  int i_bits = c_bits - g - p;
  if (i_bits < 0)
    fatal("alloy: PHT size too small for g=%d and p=%d (need at least 2^%d entries)", 
          g, p, g + p);
  d->config.alloy.i_bits = i_bits;

  // --- Initialize GBHR to all 1s ---
  d->config.alloy.gbhr = (1u << g) - 1;
  d->config.alloy.gbhr_mask = (1 << g) - 1;

  // --- Initialize PaBHT ---
  d->config.alloy.pabht_size = pabht_size;
  d->config.alloy.pabht_bits = p;
  d->config.alloy.pabht = calloc(pabht_size, sizeof(unsigned int));
  if (!d->config.alloy.pabht)
    fatal("couldn't malloc alloy PaBHT");
  
  // Initialize all PaBHT entries to all 1s
  unsigned int pabht_init = (1u << p) - 1;
  for (int j = 0; j < pabht_size; j++)
    d->config.alloy.pabht[j] = pabht_init;

  if(!pht_size || (pht_size & (pht_size - 1)) != 0)
    fatal("PHT size, `%d', must be non-zero and a power of two", pht_size);

  // --- Initialize three PHTs ---
  d->config.alloy.pht_size = pht_size;
  d->config.alloy.pht_global = calloc(pht_size, sizeof(unsigned char));
  d->config.alloy.pht_local = calloc(pht_size, sizeof(unsigned char));
  d->config.alloy.pht_mixed = calloc(pht_size, sizeof(unsigned char));
  
  if (!d->config.alloy.pht_global || !d->config.alloy.pht_local || !d->config.alloy.pht_mixed)
    fatal("couldn't malloc alloy PHTs");

  d->config.alloy.pht_mask = pht_size - 1;

  // --- Initialize all counters to 1 (weakly not-taken) ---
  for (int j = 0; j < pht_size; j++) {
    d->config.alloy.pht_global[j] = 1;
    d->config.alloy.pht_local[j] = 1;
    d->config.alloy.pht_mixed[j] = 1;
  }

  break;
}
    

  default:
    panic("bogus branch direction predictor class");
  }

  return pred_dir;
```

**Config printing**
Then we move to the `bpred_dir_config()` method where once again we need to define our predictor

in the `switch (pred_dir->class)` we need to add the `case BPredAlloy`:

```c
  case BPredAlloy:
  fprintf(stream,
    "pred_dir: %s: alloy: PHT=%u entries, PaBHT=%u entries, g=%d, p=%d, i_bits=%d\n",
    name,
    pred_dir->config.alloy.pht_size,
    pred_dir->config.alloy.pabht_size,
    pred_dir->config.alloy.g,
    pred_dir->config.alloy.p,
    pred_dir->config.alloy.i_bits);
  break;
```

**Configuring the top level predictor:**
then we move to the `bpred_config()` method where in the first switch case we add a case for our predictor:

```c
case BPredAlloy:
  bpred_dir_config(pred->dirpred.alloy, "alloy", stream);
  fprintf(stream, "btb: %d sets x %d associativity",
          pred->btb.sets, pred->btb.assoc);
  fprintf(stream, "ret_stack: %d entries", pred->retstack.size);
  break;
```

**Stats registration name:**
in `bred_reg_stats()` we add a case so our predicor is recognised:
```c
    case BPredAlloy:
      name = "bpred_alloy";
      break;
```

**Direction lookup with majority voting**
in `bpred_dir_lookup()` above the default of the switch case we add this block

```c

    case BPredAlloy: {
  unsigned int gbhr = pred_dir->config.alloy.gbhr & pred_dir->config.alloy.gbhr_mask;
  
  // Get PC bits
  unsigned int pc_index = (baddr >> MD_BR_SHIFT) & ((1 << pred_dir->config.alloy.i_bits) - 1);
  
  // Get PaBHT entry (local history)
  unsigned int pa_index = (baddr >> MD_BR_SHIFT) & (pred_dir->config.alloy.pabht_size - 1);
  unsigned int pa_bhr = pred_dir->config.alloy.pabht[pa_index];

  // Compute three PHT indexes by concatenating PC[i] with histories
  unsigned int idx_global = (pc_index << pred_dir->config.alloy.g) | gbhr;
  idx_global &= pred_dir->config.alloy.pht_mask;
  
  unsigned int idx_local = (pc_index << pred_dir->config.alloy.p) | pa_bhr;
  idx_local &= pred_dir->config.alloy.pht_mask;
  
  unsigned int idx_mixed = (pc_index << (pred_dir->config.alloy.g + pred_dir->config.alloy.p)) | 
                           (gbhr << pred_dir->config.alloy.p) | 
                           pa_bhr;
  idx_mixed &= pred_dir->config.alloy.pht_mask;

  // Majority vote on MSBs (>=2 means taken)
  int taken_votes = 0;
  if (pred_dir->config.alloy.pht_global[idx_global] >= 2) taken_votes++;
  if (pred_dir->config.alloy.pht_local[idx_local] >= 2) taken_votes++;
  if (pred_dir->config.alloy.pht_mixed[idx_mixed] >= 2) taken_votes++;

  // Return pointer to the mixed counter (for compatibility)
  return (char *)&pred_dir->config.alloy.pht_mixed[idx_mixed];
}
```

This function:
1. Retrieves the global history (GBHR) and PC bits
2. Computes the PaBHT index from the branch address and reads the local history
3. Builds three separate PHT indexes:
   - **Global:** `PC[i] | GBHR[g]`
   - **Local:** `PC[i] | PaBHT[p]`  
   - **Mixed:** `PC[i] | GBHR[g] | PaBHT[p]`
4. Performs majority voting on the three PHT counter MSBs
5. Returns a pointer (actual prediction logic is in bpred_lookup)

**Lookup hook**
now we move to `bpred_lookup()` where we again modify the switch case and add our predictor above the def case

```c
    case BPredAlloy:
      if ((MD_OP_FLAGS(op) & (F_CTRL|F_UNCOND)) != (F_CTRL|F_UNCOND)) {
        struct bpred_dir_t *d = pred->dirpred.alloy;
        unsigned int gbhr = d->config.alloy.gbhr & d->config.alloy.gbhr_mask;
        
        // Get PC bits
        unsigned int pc_index = (baddr >> MD_BR_SHIFT) & ((1 << d->config.alloy.i_bits) - 1);
        
        // Get PaBHT entry (local history)
        unsigned int pa_index = (baddr >> MD_BR_SHIFT) & (d->config.alloy.pabht_size - 1);
        unsigned int pa_bhr = d->config.alloy.pabht[pa_index];

        // Compute three PHT indexes
        unsigned int idx_global = ((pc_index << d->config.alloy.g) | gbhr) & d->config.alloy.pht_mask;
        unsigned int idx_local = ((pc_index << d->config.alloy.p) | pa_bhr) & d->config.alloy.pht_mask;
        unsigned int idx_mixed = ((pc_index << (d->config.alloy.g + d->config.alloy.p)) | 
                                  (gbhr << d->config.alloy.p) | 
                                  pa_bhr) & d->config.alloy.pht_mask;

        // Store pointers to all three counters for update
        dir_update_ptr->alloy_global = &d->config.alloy.pht_global[idx_global];
        dir_update_ptr->alloy_local = &d->config.alloy.pht_local[idx_local];
        dir_update_ptr->alloy_mixed = &d->config.alloy.pht_mixed[idx_mixed];
        
        // Use pdir1 to point to mixed for compatibility
        dir_update_ptr->pdir1 = (char *)dir_update_ptr->alloy_mixed;
        
        // Majority vote on MSBs
        int taken_votes = 0;
        if (*dir_update_ptr->alloy_global >= 2) taken_votes++;
        if (*dir_update_ptr->alloy_local >= 2) taken_votes++;
        if (*dir_update_ptr->alloy_mixed >= 2) taken_votes++;
        
        dir_update_ptr->dir.bimod = (taken_votes >= 2);
      }
      break;
```

This computes all three PHT indexes, stores pointers to all three counters in the update structure, performs majority voting, and stores the final prediction.

**Update Hook**
The predictor update happens in the `bpred_update()` method. The Alloy predictor updates all three PHT counters and both history registers. We add the following code after the standard PHT counter update:

```c
  /* update state (but not for jumps) */
  if (dir_update_ptr->pdir1)
    {
      if (taken)
	{
	  if (*dir_update_ptr->pdir1 < 3)
	    ++*dir_update_ptr->pdir1;
	}
      else
	{ /* not taken */
	  if (*dir_update_ptr->pdir1 > 0)
	    --*dir_update_ptr->pdir1;
	}
    }

  /* update alloy predictor's three PHT counters and history registers */
  if (pred->class == BPredAlloy && (MD_OP_FLAGS(op) & (F_CTRL|F_UNCOND)) != (F_CTRL|F_UNCOND))
    {
      struct bpred_dir_t *d = pred->dirpred.alloy;
      
      /* Update all three PHT counters (saturating increment/decrement) */
      if (dir_update_ptr->alloy_global) {
        if (taken) {
          if (*dir_update_ptr->alloy_global < 3)
            ++*dir_update_ptr->alloy_global;
        } else {
          if (*dir_update_ptr->alloy_global > 0)
            --*dir_update_ptr->alloy_global;
        }
      }
      
      if (dir_update_ptr->alloy_local) {
        if (taken) {
          if (*dir_update_ptr->alloy_local < 3)
            ++*dir_update_ptr->alloy_local;
        } else {
          if (*dir_update_ptr->alloy_local > 0)
            --*dir_update_ptr->alloy_local;
        }
      }
      
      if (dir_update_ptr->alloy_mixed) {
        if (taken) {
          if (*dir_update_ptr->alloy_mixed < 3)
            ++*dir_update_ptr->alloy_mixed;
        } else {
          if (*dir_update_ptr->alloy_mixed > 0)
            --*dir_update_ptr->alloy_mixed;
        }
      }
      
      /* compute PaBHT index - should match lookup logic */
      unsigned int index_pa = (baddr >> MD_BR_SHIFT) & (d->config.alloy.pabht_size - 1);
      unsigned int mask_p = (1u << d->config.alloy.pabht_bits) - 1;
      
      /* update local history for this branch address */
      unsigned int old_pa = d->config.alloy.pabht[index_pa] & mask_p;
      unsigned int new_pa = ((old_pa << 1) | (taken ? 1u : 0u)) & mask_p;
      d->config.alloy.pabht[index_pa] = new_pa;
      
      /* update global history register */
      d->config.alloy.gbhr = ((d->config.alloy.gbhr << 1) | (taken ? 1u : 0u)) & d->config.alloy.gbhr_mask;
    }
```

Key points:
1. **All three PHT counters** are updated using standard 2-bit saturating counter logic
2. The **PaBHT entry** for this branch address is shifted and updated with the branch outcome
3. The **GBHR** is shifted and updated with the branch outcome
4. The indexing scheme matches the lookup logic exactly
5. This update happens **for all conditional branches**, not just on BTB hit/miss

### Sim-outorder.c
Adding CLI option and wiring them to `bpred_create`


**Parameters definition:**
Definition of the parameters for the new predictor under the `simulator options ` section
```c
/*Alloy predictor config */
static int alloy_nelt = 0;
static int alloy_config[4];
```

**Option registration:**
Modification of the ```opt_reg_int_list()```:
```c
opt_reg_int_list(odb, "-bpred:alloy",
    "alloy predictor config (<pht_size> <pabht_size> <p> <g>)",
    alloy_config, /* target array */ 4,
    &alloy_nelt,  /* number parsed */
    /* default */ NULL,
    /* print */ TRUE,
    /* format */ NULL,
    /* accrue */ FALSE);
```

**Option handling:**
Add the new option to ```sim_check_options()```:
```c
  else if (!mystricmp(pred_type, "alloy"))
{
  if (alloy_nelt != 4)
    fatal("bad alloy predictor config (<pht_size> <pabht_size> <p> <g>)");

  if (btb_nelt != 2)
    fatal("bad btb config (<num_sets> <associativity>)");

  pred = bpred_create(BPredAlloy,
    /* bimod table size */ 0,
    /* l1 size = PHT size */ alloy_config[0],
    /* l2 size = PaBHT size */ alloy_config[1],
    /* meta table size */ 0,
    /* history reg size = g bits */ alloy_config[3],
    /* xor = p bits */ alloy_config[2],
    /* btb sets */ btb_config[0],
    /* btb assoc */ btb_config[1],
    /* ret-addr stack size */ ras_size);
}
```

Note the parameter mapping: `alloy_config[2]` is `p` and `alloy_config[3]` is `g`.

## Key Implementation Details

### Three-PHT Voting Architecture
The predictor maintains **three separate Pattern History Tables** (PHTs), each with its own indexing scheme:
- **Global PHT:** `index = PC[i] | GBHR[g]` - captures global branch correlation
- **Local PHT:** `index = PC[i] | PaBHT[p]` - captures per-address local patterns  
- **Mixed PHT:** `index = PC[i] | GBHR[g] | PaBHT[p]` - captures combined correlations

The final prediction is determined by **majority voting** on the MSBs of the three counters (≥2 means taken).

### Indexing Scheme
- **PC bits (i):** Automatically computed as `i = log2(pht_size) - g - p`
  - Constraint: `pht_size >= 2^(g+p)` ensures `i >= 0`
- **PaBHT Index:** `(baddr >> MD_BR_SHIFT) & (pabht_size - 1)`
  - Simple direct mapping from branch PC to local history entry
- **PHT Indexes:** Built by concatenating PC bits with history bits:
  - Global: `(PC[i] << g) | GBHR[g]`
  - Local: `(PC[i] << p) | PaBHT[p]`
  - Mixed: `(PC[i] << (g+p)) | (GBHR[g] << p) | PaBHT[p]`

### Initialization
- **GBHR:** Initialized to all 1s (`(1 << g) - 1`)
- **PaBHT entries:** Each initialized to all 1s (`(1 << p) - 1`)
- **PHT counters:** All initialized to 1 (weakly not-taken)

This creates a slightly biased initial state favoring not-taken predictions until the predictor learns branch behavior.

### Update Flow
1. **Prediction (lookup):** 
   - Compute all three PHT indexes
   - Read three counters
   - Perform majority vote → final prediction
   - Store pointers to all three counters for update
2. **Update (after resolution):**
   - Update all three PHT counters independently (saturating inc/dec)
   - Shift and update PaBHT entry for this branch with outcome
   - Shift and update GBHR with outcome

### Fixes Applied from Previous Version
The following issues were corrected from the initial single-PHT implementation:

1. **Architecture change:** Replaced single concatenation-based PHT with three separate PHTs and majority voting for better accuracy across diverse branch behaviors.

2. **Computed PC bits:** Changed from hardcoded or user-specified `i_bits` to automatic computation `i = c - g - p`, ensuring proper index space utilization.

3. **Initialization bias:** Changed from "strongly taken" (3) to "weakly not-taken" (1) for counters, and from zeros to all-1s for history registers, providing better cold-start behavior.

4. **Complete counter updates:** All three PHT counters are now updated on every branch, not just a single selected counter, allowing each component to learn independently.

5. **Consistent indexing:** Ensured lookup and update use identical index computation logic for all three PHTs.

## Troubleshooting

-**Crash on startup:** Ensure `pht_size`/`pabht_size` are power of two as its a limitation of simplescalar.

## Contributors
- Pavel Petrov Angelov
- Yunuz Necib Yunuz