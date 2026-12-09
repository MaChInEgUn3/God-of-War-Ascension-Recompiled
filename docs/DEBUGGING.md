# Debugging playbook

Lessons that cost days; keep them.

* **Game asserts are `twu r1,r1` traps and the lifter ignores them.** The first red line in the TTY is the first real
  assertion; everything after it is garbage state. Look for the *first* anomaly.
* **stdout and stderr interleave unpredictably** (HLE `printf` vs TTY). Never infer ordering from a merged log.
* **Function-entry tracer**: `PPU_TRACE_FUNCS=375754,3754a8 python ppu_lifter.py ...` (workers inherit the env), then
  run with `PPU_TRACE_MAX` and `PPU_TRACE_DUMP=<fn>,<reg>,<len>`. Re-lifting costs about 35 s, a full rebuild about 7 min.
* **Static analysis**: `analysis/ppudis.py <from> <to> [elf]` (capstone; maps addresses through the ELF program headers of the decrypted `EBOOT.elf`) and `analysis/findstore.py <ea>` (finds `lis`+displacement
  reads and writes of a global). capstone prints `add/subf/addi` as `addc/subfc/addic`; the lifter works from encodings.
* **Host-stack offsets in `[GCS:...]` call chains are not guest offsets**; they only name the functions involved.
* **Memory watch**: `GOW_GUARD=<hex ea>` arms the page guard (reports the writer function and chain).
* **GCM**: `GCM_MEMTABLE=970F50` dumps the title's mapping table and allocator list at each map/unmap;
  `GCM_UNMAP_STACK=1`, `GCM_UNMAP_SCAN=<hex,hex>`, `GCM_UNMAP_DUMP=1`.
* **SPU spins**: `SPU_SPIN_N=<n>` lowers the GETLLAR spin report threshold (default 4M) and dumps the code around pc + r0..r15; `RSX_SEMLOG=1` logs RSX semaphore/label methods.
* **SPURS**: `SPURS_PM_PIPE=1` (WWS pipeline counters; idle runs only first 8 per wid, active runs up to 3000), `SPURS_KEEP_READY=1` (kernel does not consume readyCount), `SPURS_WID_STATS=1` (runs per workload), `SPU_IRQTRACE=1` (SPU interrupts; nested takes dump the runtime-built shim), `SPURS_ZLOG=1` (every Edge Zlib inflate element, raw words), `SPURS_TRACE=1`, `PS3_SCTRACE=1`, `GOW_LLE_DUMP=<s>` (live CellSpurs), `GOW_LLE_WATCH=1`, `PS3_HLE_ARGS=<nid>`.
* **Editing gotcha**: in tool-driven Python heredocs, an escaped newline inside a C string can turn into a real
  newline. Compile after every such edit.
* **Who waits for whom (timeline)**: `PS3_FTRACE=<start s>:<seconds>:<path>` records PPU blocking (including the HLE `cellFsRead`/`cellFsAioRead`/`cellFsWrite` calls, as `fs_read`/`fs_write` spans: they never enter the lv2 dispatcher), SPU channel waits, the RSX walker's drains and (Vulkan) every synchronous submit as a GPU_WAIT span (a=3, b = caller RVA; resolve against the link map), then `tools/ftrace_report.py <path>` in the toolkit. `[pm-prof-ch]` (with `SPURS_PM_PROF`) splits each busy workload's channel-read time by channel; `SPU_DECPC=<n>` prints which host return addresses read the decrementer most (a spinning backoff shows as one site).
* **Draw batching (Vulkan)**: `VK_DRAW_BATCH=1` (port default) records engine draws into one submission, with up
  to `VK_DRAW_BATCH_MAX` (default 512, max 1024) per batch. `VK_DRAW_BATCH=0` goes back to a submit and fence wait
  per draw, which is the first thing to try when a rendering bug might be an ordering one. With it on, depth
  snapshots, texture uploads (64 MB staging ring) and clears are recorded into the same batch; only readbacks and
  the present wait. The log prints
  "draw batching: on" once and then a draws/submissions count every 16384 flushes.
* **Run-time selectable tracer**: lift once with `PPU_TRACE_FUNCS=all`, then pick functions per run with
  `PPU_TRACE_ADDRS=3c93e8,2a0000-2b0000` (hex, ranges allowed) and cap with `PPU_TRACE_MAX`. The GoW:A port defaults `PPU_TRACE_ADDRS=0` (trace nothing). Each line shows
  `tid`, `r3..r7`, `lr` and `us=` (host microseconds on a steady clock: the gap between two entries times what ran
  between them, e.g. each call of a guest wait loop when the next traced entry follows it). With `PS3_FTRACE` on,
  every traced entry is also an instant of kind 15 on the timeline (who = tid, a = function, b = r3), so what the
  SPU side did during a guest wait reads off one file on one clock (`analysis/ftwait.py <trace> [obj=wid ...]`:
  per waited job list the wait's length, that workload's runs inside it, kernel threads busy, busy time by
  workload, nap time). The tracer switches itself off when `PPU_TRACE_MAX` lines are spent and `PPU_TRACE_MAX=0`
  disables it: for a window late in a run keep the cap high (400000) and trace few functions; a trace that logs
  from boot fills a small cap in the menus, so check that its lines reach the scene before reading counts per
  frame off it. A store watch (`SPU_LLWATCH`) slows the watched run several times over: use the ORDER of its
  events, not their times.
* **A counter in the FIFO walker's full loop does not see every method**: runs of plain methods (no effect of
  their own outside the draw engine) take a fast path straight to `rsx_draw_engine_method`. A diagnostic placed in
  the full loop must be listed in `gcm_walk_plain`'s gates, or it reads zero for those methods; this is how
  `GCM_REPORT_STATS` reported "never enabled, never cleared" for a title that does both (fixed: it is a gate now).
  Check a zero from such a counter against the register census (`RSX_REG_CENSUS=<methods>`) before building on it.
  `ENG_OCCL_STATS=<s>` (changes nothing) prints how a title brackets its ZPASS reports: clears by type, enable
  writes, type-1 reports closing a bracket with draws against bare ones, draws inside brackets and how many of
  them write no colour or no depth. `GCM_ZPASS_VALUE=<hex>` sets the answer written to main-memory reports
  (default 0xFFFF): 0 shows whether the title acts on the value at all, at the price of a broken image.
  A pass dump with `RSX_ENGINE_PASS_DUMP_DRAWS=1` writes the report methods into `draws.txt` (`m 17C8`, `m 17CC`,
  `m 1800`); `analysis/occlbr.py <dump dir>` turns that into the brackets by number of draws and, for one-draw
  brackets, the pass, the write masks and the size of the test draw. The dump directory must exist before the
  run: a missing directory writes nothing and says nothing.
  In such a dump every draw's `after:` line ends with `changed N`, the depth pixels that differ from the read-back
  after the previous draw: for a depth-writing test draw, `changed 0` sizes "hidden" without any GPU query (check
  the depth function: with less-or-equal a repeat of the same mesh also changes nothing).
  `GCM_REPORT_AGE=<lo>-<hi>` (hex EA range of report slots; changes nothing) prints every 20 s how old a slot's
  report is when an SPU job fetches it, which value and +0xC word it holds then, and how many slots held a
  non-zero +0xC word just before the walker wrote them: whether a report's value may still be corrected after
  the write.
  `PS3RECOMP_ENG_OCCL_QUERY=1` gives each one-draw ZPASS bracket a host occlusion query and only counts; `=2`
  also corrects a hidden test's report value to 0. Every 20 s: `[occl-query]` tests with a query, answers visible /
  hidden / never came, how long after the report the answer was seen, what was known when an SPU job fetched a
  tested slot, and (mode 2) values patched against slots rewritten first. Validate the hidden share against a
  dump's `changed 0` on a still view. The GoW:A port flips it in-run with `GOW_AB=occl,<s>,<start>` (off against
  mode 2); the lever acted if draws per frame differ between on and off windows. `PPU_TRACE_DUMP=<fn>,<reg|0xEA>,<len>[,<hops>]` also dumps memory (a `reg` of 32 or more is an
  absolute guest address; `hops` follows pointers first). `PPU_TRACE_DUMP2` takes a second spec of the same form,
  so one entry can show an object and a block it points to. The `all` build is slower; relift without it for normal runs.
* **Which functions go with a kind of frame** (needs the `all` lift): `PPU_FRAME_FUNCS=<hex ea of a guest frame
  counter>` (GoW:A: `975888`) counts the entries of every guest function per value of that counter, all threads.
  The port marks a frame it wants explained with `ppu_frame_funcs_mark()`. For the first marked frame the
  tracer prints `[frame-funcs] frame F, ...: only here / only in the other / count changes` against the frame
  before, and the same for the frame before against its predecessor. After 15 and after 30 marks it prints, for
  the marked frames and the frames one and two before them, the functions entered in at least 85% of those and
  in at most 30% of all frames since the first mark (`with it`), and the ones in at most 15% of those and at
  least 80% of all (`missing there`). A single diff is noise from the other threads; the statistics are what to read.
  After 150 and 300 marks it prints the statistics again and adds `entries per frame, marked / other frames`: the
  40 functions entered most often more per frame in marked frames than in the others (at least 1.5 times and 4):
  the same code doing more work. The port's `GOW_DIP_MARK=1` marks the 100 frames after a burst of texture
  releases (5 within 30 frames, from 150 s after the first release) as an example of a marker.
* **Reading an in-run A/B on a host with periodic dips**: run `GOW_AB=<lever>,1,<start s>` (1 s windows) and
  `python analysis/abphase.py <log>...`: on/off frames apart for normal seconds and for seconds inside a dip
  (median of frames over +-4 windows below 16.5), each with its standard error. A 5 s on/off pattern can alias
  with a dip that comes every ~30 s. On the test host those dips are a machine-wide CPU burst every 27-30 s
  (STATUS, 2026-11-23), so a host sampler run alongside (one line a second: the wall clock and the host's CPU
  use) labels the seconds directly: fit the lag between the log's flip clock and the wall clock per run by the
  most negative correlation of frames a second with the burst, then compare on and off inside quiet seconds
  (no burst in the second or the seven before it); the slow tail of a dip lasts longer than the burst.
  A fit over a wide range of lags can land seconds off in a run with a weak correlation: print the wall clock
  before each run and anchor the lag on the log file's creation time (the flip clock's zero came 0.4-1.8 s
  after it in 12 well-fitted runs), then refine inside +-1 s. Fix the classes and the fit before the launch,
  and when a rule is changed after the tables are seen, report both readings.
  `python analysis/ftbins.py <ftrace> [bin s]` bins a `PS3_FTRACE` file by time:
  flips per bin, the (thread, kind) rows whose milliseconds per bin vary most, and the longest spans.
* **Who calls through a table of handlers**: `PPU_ICALL_TABLE_LOG=<ea>,<lo>,<hi>` reads the struct pointer at
  guest address `<ea>` (with `PPU_ICALL_TABLE_DIRECT=1`, `<ea>` is the struct itself), prints the function
  addresses behind its descriptor slots from offset `<lo>` to `<hi>` once, and then every indirect call that
  lands on one of them, once per slot and return address: `[icall-table] slot +0xNN -> func 0x.. called with lr
  0x.. r3 0x..`.
* **Guest memory probes** (port): `GOW_PEEK=<ea>,<words>[;<ea>,<words>...]` logs every change (20 ms poll; up to 8
  regions of 32 words; in Bash write `GOW_PEEK="a,n;b,m"` so the `;` is not a command separator); `GOW_SCAN=<hex bytes>`
  logs where a byte pattern appears. Both are host threads; times are ms since start.
* **GCM FIFO park**: `GCM_PARK_WAIT=1` (default in the port) keeps the walker on a self-JUMP park until the title
  patches it, instead of resyncing to `put` (`jump-park`/`stuck-get`). `GCM_RECDBG=1` prints every JUMP and a FIFO dump
  at each resync.
* **RSX semaphores**: `GCM_SEMA_ACQUIRE=1` (default in the port) blocks the walker on NV406E SEMAPHORE_ACQUIRE;
  with `GCM_RECDBG=1` every release and every acquire outside the `0x062xxxxx` ring is logged, plus one
  `ACQUIRE blocks ...` line per blocking point.
* **WWS / SPU tracing**: `SPU_WWSJOB=1` (job entries per wid, 40 each), `SPURS_PM_DMA_WID=<n>` (every DMA of
  workload n's PM runs), `SPU_DMA_IMG=<n>` (every DMA of SPU image n), `SPU_INTERP_STATS=1` (interpreter hand-offs and
  steps per image), `SPU_WAITLOG=1` (WAIT_SIGNAL exits; the enter line also shows `cpu=`/`lockwait=`/`atomics=`
  since the last exit, which separates compute from blocking).
* **Heap / memory corruption**: `GOW_HEAPWALK=<hex sentinel>[,...]` (port) walks a game heap's circular free list
  (size +0, next +4) every 50 ms and reports the first link that leaves it; `SPU_DMA_EA=<lo>-<hi>` logs every SPU
  PUT-class DMA overlapping a range; `GOW_GUARD=<ea>` then names the writer (`CLEARED` lines carry a guest
  backtrace); `PS3_NULL_READ_STACK=1` adds the guest stack to `[null-read]` (its `guest-fn` is the last traced
  function, not necessarily the reader).
* **Progress and profile**: `GOW_HEARTBEAT=<s>` prints `t`, the flip count and the game frame counter
  (`*(0x9710C8)`) every s seconds, so a run that never stalls still says how far it got. `SPURS_PM_PROF=<s>` prints
  each workload's share of wall time in policy-module runs (`w<wid>=<pct>%/<runs>`, and the total = how busy the
  single kernel thread is); `SPU_TASK_PROF=<s>` prints per task image the count, average time and share spent
  waiting for the taskset LS lock. `[pm-prof]` entries read `w<wid>=<pct>%/<runs>i<pct>%`, where the `i` part is
  the share of that workload's time spent in the SPU interpreter (runtime-loaded job code with no lift).
  `GOW_MAIN_PROF=<s>` samples the main PPU thread's guest call chain every 2 ms and prints the top chains
  (`ra <innermost return address> in <caller fn>  lr <live LR>`), i.e. where each frame waits. The live LR is the
  most recent call, inside a leaf or an HLE import the back chain cannot show. An `lr` right after a `bl` to an
  import stub (`0x628xxx`) means time inside that firmware HLE; `analysis/imp.py` plus the NID database name it.
  `SPURS_TASK2_PROF=<s>` times `cellSpursCreateTask2` (calls, share of wall, avg/max) and splits `CreateTask` into
  stages.
* **What the GPU drew (Vulkan, needs `PS3RECOMP_VK_GUEST_PROGRAMS=1`)**:
  * `PS3RECOMP_VK_DUMP=<file>` with `PS3RECOMP_VK_DUMP_EVERY=<n>` writes every n-th presented frame as PPM; a
    `%05u` in the name keeps a numbered sequence. `analysis/ppm2png.py` converts one frame;
    `analysis/sheet.py "<glob>" <out.png>` builds a 3x3 contact sheet.
  * `PS3RECOMP_VK_DUMP_SURFACES=<present#>,<dir>` writes every engine colour target at that present and logs its
    value range. A surface holding only its clear value means no draw reached it.
  * `RSX_ENGINE_PASS_DUMP=<dir>` (with `_AFTER=<s>`, `_MAX=<passes>`, `_DRAWS=1`) writes `passes.txt` (targets, zeta,
    depth/blend/stencil state per pass) and `draws.txt`, one line per draw with the viewport, vertex attribute 0
    (location/offset and first element) and transform constants 264..267. `RSX_ENGINE_SHADER_DUMP=<dir>` writes each
    pipeline's HLSL. Stencil reads `st <on> sf <func> ref <ref> m <func mask>/<write mask> op <fail>/<zfail>/<zpass>`.
    `passes.txt` also gets, in pass order, an `xfer read|wrote` line for every 2D transfer that syncs guest memory
    with an engine surface (source/destination surface, non-zero pixel count: shows where a copy-out of the scene
    falls and whether it carried anything) and a `drop (<reason>)` line for every guest draw the engine dropped
    (topology, vertex fetch, pipeline, no target). `RSX_ENGINE_COHERENCE_LOG=<n>` logs the first n syncs to stderr.
  * `VK_ENG_DEBUG_NODS=<mask>` turns pipeline tests off: 1 depth, 2 stencil, 4 culling, 8 colour mask. If an
    image appears with a test off, that test is what rejects the draws.
  * Reading a pass dump for a wrong image: find the first `passNNN_tK.ppm` that shows it, then look at that
    pass's inputs. Each draw line in `draws.txt` reads `blend <on> <src>/<dst> a <src>/<dst> eq <rgb>/<alpha> k
    <SET_BLEND_COLOR>`, and each texture in `passes.txt` gives its declared size next to the target it names. Two
    bugs found this way (2026-11-11): blend factors `0x8001`-`0x8004` with a constant nobody applied, and textures
    declaring less than the target at their address (a pass whose image did not change the target at all was the
    sign). Filter both files to the passes in question; a frame is 60-90 passes and thousands of draw lines.
  * `VK_BLEND_CONST=0` maps the constant blend factors to ONE again, and `RSX_SUBRECT_TEX=0` binds the whole target
    to a texture that declares only its top-left part: the behaviour before those two fixes, for comparison.
    `RSX_SUBRECT_TEX=2` keeps the fix but sends a colour part through guest memory instead of the copy on the GPU
    (`[eng-stats]` then shows it under `s2guest`; the copy counts under `csnap`).
  * Shadows that look swapped (a dark scene with small lit patches where objects should cast shadows):
    `RSX_SHADOW_CMP_LOG=1` prints the first distinct depth-comparison set-ups a title uses (`[shadow-cmp] unit
    ... format ... func ...`), and `RSX_SHADOW_CMP_FLIP=1` evaluates the comparison as "reference against
    stored depth", the order used before 2026-11-15, instead of "stored depth against reference" (off by
    default; STATUS, 2026-11-15). Compare two
    runs of the same build on frames with the same camera; sort the frame files by number, not by name.
  * Comparing two runs by picture: print the brightness of EVERY dumped frame of each run, not of the last
    few. Runs of the same length are not at the same point of a scene (a faster build gets further, a
    fight goes differently), and a scene can change state part-way; a whole night went into a "fault"
    that was one run ending 45 s earlier than the other. For a controlled pair use a view that repeats
    (a save with no input) or a pad-recording replay, and compare frames at equal present numbers.
  * Which render state a title uses at all: `RSX_REG_CENSUS=<hex method>,<hex method>,...` prints, every
    `RSX_REG_CENSUS_EVERY` pipeline look-ups (default 500000), the first 8 distinct values each listed
    register held and how many look-ups saw each (`[reg-census] 0A68: 00000000 x4853292 00000001 x546708`).
    Read the last block. Equal counts on two registers tie them to the same draws (here: polygon offset,
    the depth control word and the front-face setting of the shadow casters). Take the method numbers from
    the toolkit's own tables, not from memory: two of the first list's were wrong.
  * What a title reads and when: `FS_READ_ALL=1 FS_READ_PATH=1 FS_CALLER=1` logs every read with its file,
    every open with the guest function that made it and every seek. A title that keeps its data in a few
    big archives says little that way; rebuild each descriptor's position from the seeks and the reads'
    byte counts and look the position up in the archive's table of contents to get the entry being read
    (a PSARC's table is in its first bytes, the names in its first entry). That shows which package of
    which area is loaded, whether it is read whole, and what a scene never asks for.
  * Polygon offset and depth clamp: `PS3RECOMP_ENG_POLY_OFFSET=0` draws without the guest's polygon offset
    and `PS3RECOMP_ENG_DEPTH_CLAMP=0` always clips at the near and far planes (the behaviour before either
    was honoured). A pass dump's `draws.txt` shows ` po <factor>/<bias>` on every draw that has the fill
    offset on. To check that an offset reaches a depth target, dump the same second of a view that repeats
    with the switch on and off and compare each pass's depth minimum in `passes.txt`: passes with only
    static geometry repeat to the last digit inside one run, so any difference between the runs is the
    offset; it must be larger with the offset on.
  * A whole feature can be taken out at the title's own frame table to see what it costs or what it draws:
    the frame is a list of records run by one function, and skipping a record there removes its draws and
    its job runs together (a skip in the renderer removes only the draws, and measures nothing when the
    other side binds). That needs a private build that edits the lifted function, kept out of every
    published tree; note that a record skipped in the first pass may be run again by the second.
* **Hitches**: `ENG_SLOW_MS=<ms>` logs every draw end slower than that with its time by phase (`[eng-slow] ...
  | us: fetch pipe tex idxbuild be rest`), `VK_SLOW_MS=<ms>` every slow driver call (`[vk-slow]`). A large `pipe`
  is a pipeline being created, mostly the shader translation. The translations are kept on disk in
  `PS3RECOMP_SPIRV_CACHE` (port default `%LOCALAPPDATA%\gow-ascension-recomp\spirv_cache`); point it at a
  directory that does not exist to run without the disk cache, for example to measure a cold start.
  `PS3RECOMP_SPIRV_TIME=1` prints, every 50 translations, the time in parse, link and io map, and SPIR-V
  generation (`[spirv-time]`). `PS3RECOMP_SPIRV_OPT=full` runs glslang's whole pass list on each shader as
  before 2026-11-12 (about 35 ms more per shader); the default generates without passes and validates, and a
  line `[spirv] a shader needed the legalization passes` says when one did not validate; `=0` skips the check
  too (measuring only). A cache file is used only by a build with the same translator revision and the same
  mode. To time pass lists outside the game, point a small program at a cache directory written with `=0`: the
  file is 13 header words, the key (word 11 gives its length in bytes), then the SPIR-V words (word 12).
  * **`[eng-slow]` stops after 64 lines.** A total summed from those lines is the first 64 slow draw ends of a
    run. For a whole run set `ENG_PHASE_STATS=<s>` as well: every `<s>` seconds it prints `[eng-stats]` with the
    time in all draw ends by phase, a line `ends over <ms> ms: N, T ms | fetch pipe tex idxbuild be rest` for
    those over `ENG_SLOW_MS`, and the texture path's buckets. `python analysis/engstats.py <log>...` sums them
    over the run, with the `[spirv-time]` total and the slow `vkQueueSubmit` calls.
  * **Texture cache.** `[eng-stats]` has a `tex:` line of buckets (count/ms): `miss` (a texture the cache did not
    have: hash, create, upload), `reupload` (content changed), `hash`, and a line `texture cache: N of M entries,
    E evictions in this window`. Below it, the eight textures with the most re-upload and full-hash time in the
    window (`tex L:OFFSET WxH fNN: re-uploads N (M after an engine store, K as a new image; depth D levels L)
    X ms, full hashes N Y ms`) and how many distinct textures the window touched that way. A bucket that
    empties is not a gain by itself: a wait for the GPU moves to the next caller that waits (STATUS,
    2026-11-14); judge by an in-run A/B. `RSX_VOLUME_INPLACE=0` restores a new image for every changed
    texture with depth above 1 (default: rewritten in place on a backend without 3D textures).
    `ENG_TEX_MISS_LOG=1` prints `[tex-miss]` with the key and the content hash of
    every miss. `VK_TEX_CREATE_BATCHED=1` (experiment) records a new texture's layout transition into the open
    draw batch instead of waiting on a submission of its own. `RSX_TEX_REUSE` (on by default, `=0` off) lets a miss
    take the image of a cached texture with the same content instead of decoding it again; `[eng-stats]` then
    shows `texture misses: N took a cached image, M created (X MB decoded)`. If a texture ever looks wrong
    with it on, that switch is the first thing to turn off.
  * **Comparing shader pass lists fairly.** `PS3RECOMP_SPIRV_OPT=full|val|tiny|small|legal|0` picks the list
    (default `val`), and `PS3RECOMP_SPIRV_SALT=<n>` XORs `n` into each module's header so that the GPU driver's
    own shader cache has not seen it. Use an empty `PS3RECOMP_SPIRV_CACHE` directory and a new salt per run;
    without the salt the run with the modules the driver already knows looks cheaper than it is.
* **A scene that holds still, without a person**: `SAVE_SNAP=<save dir>` in the bench harness starts from another
  save, and a `PAD_PLAY` file of a few recorded stick lines walks to a spot. The save of the 2026-11-10 played
  session opens on a still view (no input needed) that is slower than the corridor scene; STATUS.md has its
  profile.
* **Who fills the FIFO, and when**: `SPU_DMA_EA` lines carry `t=<ms>`; `SPU_DMA_EA_DUMP=<n>` hex-dumps the whole
  payload of the first n lines that had a `SPU_DMA_EA_FIND` hit. `GCM_EXEC_WATCH=<io lo>-<io hi>` logs each method the
  walker executes from that FIFO range with its time, so a block can be placed before or after the job that wrote it.
  `RSX_ENGINE_FP_LOG=1` prints each distinct fragment program the FIFO selects (material blocks executed even with no
  draw after them); in a pass dump, `draws.txt` also lists `m 08E4/1808/1824/1814` in FIFO order (an FP select with no
  BEGIN_END after it is a material block without geometry). `GCM_MARKERS=<n>` prints the title's NOP debug markers
  (`0x68750001` + ASCII; GoW:A only emits `fxZPrePassEnd`). Note `PPU_WVAL` parses with base 0: pass `0x...` (a leading
  0 means octal).
* **Who reads a range / lift vs interpreter**: `SPU_DMA_EA_GET=1` adds GET-class transfers to `SPU_DMA_EA`, with an
  `[ea-get]` line carrying the 16 source bytes as they are in guest memory at that moment (a report slot's
  `{timer, value, zero}`). `SPU_NOLIFT_IMG=<lo>[-<hi>][,...]` (with `SPU_INTERP_UNLIFTED=1`) drops the lifted code of
  those SPU images so they run in the interpreter -- an A/B for one job module (GoW:A's EDGE geometry module is image
  225, `jobmod_d93503647dd8`; its streamed fragments are 300-339). `SPU_INTERP_UNLIFTED=1` also catches a
  branch into LS code that has no lift at all (after the self-modifying-code microstep fails) and interprets it,
  logging `interpreting unlifted LS <addr> (lr ...)`, instead of halting the SPU. The interpreter shares `spu_helpers.h`, so it does not
  rule out a helper bug (M0.36 was exactly that: host NaN semantics in the float helpers).
* **What a job reads, and which way it branches** (M0.36):
  * `SPU_DMA_EA_T0=<s>` keeps `SPU_DMA_EA` (and the knobs below) silent for s seconds; `SPU_DMA_EA_PC=<hex>` keeps
    only DMAs issued from that SPU pc (lifted pcs are function entries, not the exact `wrch`).
    `SPU_DMA_EA_GETDUMP=<n>` hex-dumps the source of the first n GETs.
  * `SPU_LIST_EA=<lo>-<hi>` logs GET-list (`GETL`) elements in the range with up to 0x120 source bytes
    (`[list-get]`, cap `SPU_LIST_EA_MAX`). List elements never reach `SPU_DMA_EA`, so without this a job looks like
    it reads only its descriptor.
  * `SPU_BRTRACE=<wid>` (interpreted code only, so pair it with `SPU_NOLIFT_IMG`) logs every taken branch
    `from>to` of the policy-mode SPU running that workload, with the condition register's preferred word, folding
    repeats into `x<n>`; cap `SPU_BRTRACE_MAX`. Split by job and diff a job that emits against one that does not.
  * `SPU_ITRACE=<lo>-<hi>` (same gate) logs each instruction in that LS range with its target register(s) after
    it ran (`[it]`); `tools/spu_disasm.py` annotates it.
  * `SPU_FORCE_BR=<pc>@<wlo>-<whi>` makes a conditional branch at LS pc always taken for those wids (A/B: GoW:A
    `5414@15-17` skips the EDGE pre-cull).
* **Occlusion A/B (walker)**: `GCM_ZPASS_VALUE=<hex>` (ZPASS count written, default FFFF), `GCM_REPORT_TIMER0=1` (zero
  timer), `GCM_REPORT_SKIP=<io lo>-<io hi>` (leave those main-memory reports pending). `SPURS_PM_DMA_WID=<n>@<s>` starts
  that DMA log s seconds in (its 40000-line cap otherwise runs out during boot).
* **Video (cellVdec)**: `VDEC_LOG=<n>` logs the first n pictures handed to the title (format, destination, centre
  luma: 16 is black), `VDEC_CALLS=<n>` the first n GetPicItem/GetPicture calls with their result; `Open` prints the
  title's callback OPD. `PS3RECOMP_FFMPEG=0` forces the black-picture path.
* **Log volume**: every log line from every thread goes through one stdio lock, so a chatty line slows the game
  (1.3 M lines in 70 s cost ~40% of the frame rate). The port defaults to `PS3_VERBOSE=0`; set `PS3_VERBOSE=1` for the
  `[WAIT]`/`[evt]` lines. Per-task lines print for the first tasks only; `SPURS_TASK_LOG=1` prints all of them.
  Measure performance with the defaults.
* **Interpreted job code**: `SPU_JOBMOD_LOG=1` prints each distinct (code base `LS[0x1320]`, module header) a
  policy module jumps into with no lifted module. `SPU_INTERP_MISS=1` ranks unresolved branch targets by interpreted
  time every 20 s (`wid img pc n ms`, plus `w=` the target's first two words and `lr=` the link register). A target inside a module's image is a missing entry: feed the log to
  `analysis/interp_miss_to_extra.py` and re-lift. A target past the image is code the module does not contain.
  The micro-stepper advances a few instructions before handing off, so only the entry pc is a valid target.
* **Where blobs land in local store**: `SPU_LSA_GETLOG=<lo>-<hi>` (hex LS) prints each distinct (lsa, ea, size)
  GET into that range with the workload and the first words (GoW:A: EDGE code fragments at LS `0x11090+`).
  `analysis/lift_edge_frags.py` also takes the previous `edgefrags_register.c` as an input and keeps its placements.
  To check a run for unlifted fragment placements, run it with `SPU_LSA_GETLOG=10000-3E000
  SPU_LSA_GETLOG_EA=10000-820000 SPU_INTERP_MISS=1`, compare the EDGE wids' `[lsa-get]` placements with the
  lifted `edgefrag_<ea>_<lsa>` set, and place each `[interp-miss]` report on the flip clock by the `[flip]`
  line before it. Feed only `[lsa-get]` lines plus a copy of the previous `edgefrags_register.c` to the lift:
  miss lines in the first pass break the build hook of the patched placement. The runtime's overlay source
  table holds 2048 entries (`SPU_OVL_SRC_MAX`), and registrations past it are dropped without a message.
* **WWS job lists (GoW:A)**: `PPU_TRACE_ADDRS=464F1C PPU_TRACE_DUMP=464F1C,<list array EA>,100
  PPU_TRACE_DUMP2=464F1C,3,80,1` shows a BatchJobList's entries and its header rows at every batch wait. An entry is
  8 bytes, type in the first halfword: 0 end, 1 job, 2 sync, 3 nop, 4 jump to list. Anything else in a list is
  corruption; `SPU_DMA_EA=<lo>-<hi>` on it names the writer. `SPURS_PM_ARG_BE=1` (port default) passes the PM's
  64-bit workload argument big-endian (word 0 high, word 1 low).
* **Stuck DMA guard**: a job that re-issues the same transfer `SPU_DMA_REPEAT_LIMIT` times (default 256) for
  `SPU_DMA_REPEAT_SECS` of wall time (default 30) is halted with `[spu-dma] ... identical transfers`. Polling a
  value another agent writes (EDGE waits on the RSX label `0x70000C80` for ring space) is the same transfer too,
  so the count alone is not a hang.
* **Draws that vanish**: `[rsx engine] pipeline table full` / `drop (pipeline)` lines in `passes.txt` mean the
  backend could not create a pipeline; GoW:A's first level needs about 1300 (the table holds 8192).
* **SPURS kernel pacing**: `SPURS_PASS_SLEEP=<ms>` (default 1) is the pause between kernel passes;
  `SPURS_PASS_GREEDY=1` (GoW:A port default) skips it after a pass that found work; `SPURS_IDLE_MAX=<n>` caps the
  idle back-off (log2 passes; toolkit default 4 = every 16th pass, GoW:A port default 2 since M1.00; 0 probes every
  module every pass, the diagnostic end). A chain of backed-off WWS lists shows on a `PS3_FTRACE` timeline as
  stretches where the main thread waits and no SPU but audio runs (scratchpad `ftdead.py`).
  `SPURS_WWS_HDR_LOG=<wid>[,<wid>...]` (default off) shadows the 0x100 bytes around each listed workload's list
  header (workload data, from -0x80) every kernel pass and prints the words that changed as `[wws-hdr]` lines,
  with `ran` (0 = the module has not run since the last look, so the PPU or another SPU wrote it; 1 ran idle;
  2 found work), the idle streak and whether readyCount/signal was up. `SPURS_WWS_HDR_LOG_AFTER=<s>` starts it
  late; 400 lines at most.
  Who raises readyCount: `cellSpursReadyCountStore` prints its first 4 calls per wid (a global cap of 32 used to be
  filled by the audio workload, wid 8, and hid every other caller). `SPURS_RCSTORE_LOG=<n>` (`_AFTER=<s>`) prints
  the next n calls as `[rcstore] <QPC s> wid value tid guest-tid lr`; with `PS3_FTRACE` each call is also a 1-us
  SYSCALL mark (a = 0x5C00 + wid, b = value) on the caller's guest tid (scratchpad `ftkick.py` lines them up with
  the dead pieces). `SPURS_RC_LAT=1` prints, every 60 s, a per-wid histogram of store -> first kernel pass that
  sees the kick (`[rc-lat]`). `SPU_LLWATCH=<hex ea>` logs every SPU store into that 128-byte line (PUTLLC commit,
  PUTLLUC, plain PUT) as `[llwatch] <QPC s> spuN img wid=<running wid> pc kind ea +off:old>new`, skipping stores
  that change nothing (`_MAX`, default 400; `_AFTER=<s>`); `PPU_CASWATCH=<hex ea>` now carries the same clock
  (`_MAX`, default 200; `_AFTER`). **Blind spot:** `PPU_CASWATCH`, `PPU_WWATCH` and `SPU_LLWATCH` cannot see an HLE
  host-side store -- `ReadyCountStore` writes guest memory directly -- so "no writer seen" there is not "no writer".
  `SPURS_PASS_SLEEP_US=<us>` (default off) waits the pause on a high-resolution timer instead of `Sleep(1)` (~1.7 ms);
  200 gives ~0.53 ms, the timer's floor on Windows 11 (M0.89: no frame-rate change in GoW:A).
  `SPURS_KERN_THREADS=<n>|spus` (GoW:A port default: `SPURS_KERN_SPUS=0,1,5`, i.e. 3 threads with audio on SPU 5) runs n host kernel threads per instance, with a per-wid
  claim; thread k plays SPU k and skips workloads whose priority on SPU k is 0 when another thread may run them,
  before it consumes their readyCount or signal bit (`priority per SPU` is printed at registration). `SPURS_KERN_SPUS=<a,b,...>` sets the SPU each thread plays (and the thread count); each thread
  visits workloads in its SPU's priority order. `j<n>` in `[pm-prof]` counts job-code entries per wid;
  `m<pct>%c<pct>%` is the share of the wid's time spent in SPU channel writes (MFC commands, i.e. DMA copies) and
  channel reads (tag/event waits), measured only under `SPURS_PM_PROF`. `[pm-prof]` shows `z<pct>%` per wid (share of its time spent in idle runs, polls == 0) and `idle=` overall;
  a high idle share means the kernel is busy polling, not working.
  `SPURS_PM_EXITSTAT=<n>` prints, every n module exits, the most common exit paths (wid, last two function
  entries, r3). Divide `j` by the run count in `[pm-prof]` for jobs per module run: GoW:A's wwsjob PM runs about
  one job per run, because the HLE `selectWorkload` poll answers r3 = 0 (= "switch to wid 0") and the PM compares
  the answer with its own wid (LS `0x37A4`). Two experiments to keep a module draining, both OFF by default
  because both stop the game (all lists idle, main thread waiting on RenJobSet or the SPU task batch):
  `SPURS_PM_POLL_SLICE_US=<us>` answers the module's own wid for <us> of its run, and `SPURS_PM_RERUN_US=<us>`
  re-runs a workload at once after a run that executed jobs. The kernel's per-dispatch readyCount decrement and
  the signal-bit clear are the first suspects.
* **A/B timing hygiene**: the game keeps a FIOS cache of archive data at
  `vfs/cache/BCUS98232/fios/cache.{idx,dat}` that survives between runs. A warm cache made the menu ~30 game
  frames/s against ~20 with a cold one, and a cache left by a run killed mid-write once made the next build loop
  reopening it. Delete both files before every timed run (the `work/ab_*.sh` scripts do).
* **Draw engine time by phase**: `ENG_PHASE_STATS=<s>` prints, every `<s>` seconds, the walker's time in draw
  methods and in BEGIN_END groups. It splits that by phase (fetch, pipeline, textures, index build, backend), then
  splits textures by path: depth/colour snapshots, depth/colour stored to guest memory, hash, re-upload, miss.
  `ENG_SLOW_MS=<ms>` logs single groups slower than that, with their sizes (first 64).
  Since M0.96 the `[eng-stats]   cpu:` line gives the walker thread's own CPU time per window and per draw end
  (`GetThreadTimes`), the A/B control metric that other processes' load does not inflate. Methods are only
  counted (`methods N 0 ms`): timing each of ~2.5M methods a second with two clock reads cost the walker a large
  share of its time. `ENG_PHASE_STATS_METHODS=1` brings the per-method clocks back.
  Two lines count the draw ends whose vertices came inline (`draw ends with inline vertices: N (B inline bytes
  each), T ms, U us each | us each: fetch pipe tex idxbuild be rest`, then `of those: depth bounds test on N,
  bounds changed since the last draw N | repeat path N at U us each, not N at U us each`). The repeat / not
  split is a count, not a cost attribution: shared work such as a texture re-upload lands on whichever draw
  resolves its textures first, and moved with the draws when the split was changed (STATUS, 2026-11-14).
  A further line, `fetch worker overlap bound: X ms = sum over draws of min(fetch, pipeline + textures)`, sizes
  the idea of fetching on a second thread: it is the most that such a worker could hide per window (the
  statistics' own ~3 us inside a non-inline fetch are taken off; the clock is in microseconds).
  The `cpu:` line is the walker thread's CPU time, which includes what the thread does outside passes: use
  `rsx_busy` in the `[ab]` line, not this, for how busy the walker is.
* **What a title sends between draws**: `RSX_DRAW_SEQLOG=<s>[,<bytes>]` logs, from `<s>` seconds after the
  first method, every method and argument from the END of a triangle list whose vertices all came inline to
  the next BEGIN, for three such lists (`[draw-seq] k: 0xMMMM = 0xARG`, 400 lines at most). With `<bytes>` it
  takes only lists of that many inline bytes that follow another such list within 96 methods, i.e. inside a run.
  Without the time gate and the run condition the first lists of a run are boot and pass-end draws, and say
  nothing about a scene (a wrong reading of GoW:A's shadow passes came from exactly that). The lines carry the
  title's own program words when an upload falls in the gap: keep them out of anything published.
  Texture change detection: a sparse hash every frame, and a full hash when it differs, for a texture of 16 KB
  or less, or every `PS3RECOMP_ENG_TEXHASH_EVERY` frames (a power of two, default 8; STATUS x314 found 64 inside
  the noise). `PS3RECOMP_ENG_TEXHASH_FULL=1` hashes everything in full every frame.
  Since 2026-11-05 the GoW:A port turns on write-watch tracking first (`PS3_VM_WRITE_WATCH=1` reserves guest
  memory with `MEM_WRITE_WATCH`, `RSX_TEX_WRITEWATCH=1` uses it): a texture whose pages nothing wrote since its
  last check skips both hashes, and the staggered full hash runs every `RSX_TEX_WW_FULL_EVERY` frames (default
  16) as the net for writes Windows does not report. `[eng-stats]` counts the skips; `RSX_TEX_WRITEWATCH=2` is the
  check mode (clean verdicts still sparse-hashed and compared, `[eng-ww-check]`). Either switch at 0 restores
  plain hashing.
* **Slow Vulkan driver calls**: `VK_SLOW_MS=<ms>` logs every queue-lock wait, submit, fence wait, allocate, map,
  free and idle that takes longer, with the thread and the number of live `VkDeviceMemory` objects (up to 3000
  lines). This is how the M0.59e hang was found: seconds inside `vkFreeMemory`/`vkAllocateMemory`, outside any
  fence.
* **Where a Vulkan draw's time goes**: `VK_DRAW_PROF=<s>` prints, every `<s>` seconds, the average µs per engine
  draw in cache lookups, descriptor work, vertex/index copies, command recording and the batch flush, and splits the
  descriptor work into set allocation, uniform copies, view/sampler resolve and `vkUpdateDescriptorSets`. This found
  the constants being read back out of write-combined memory (M0.62).
  A second line (`batch flushes N: end and submit X ms, next slot Y ms (W waits for a busy slot)`) splits every
  batch flush into ending and submitting the command buffer and taking the next in-flight slot, which waits on
  that slot's fence when the GPU has not finished it.
  Then up to six lines `image destroys at line L (kind 0xK, WxH): N, X ms waiting for batches in flight`: every
  destroy of an image object by its calling line in `rsx_vulkan_backend.c` and what was destroyed (kind 1
  colour, 2 depth, 3 texture, 4 view; `| 0x10` the object held only a view, `| 0x20` nothing; `0x50` a view of a
  feedback snapshot, `0x90` a view of a target; line 0 kind `0xFFFF` is the rest when the table is full). A
  destroy waits even when the object holds only a view.
* **Is waiting for the GPU removed or moved?** The backend sums the time of every fence wait by where it is
  waited (`g_vk_wait_us[4]`: a synchronous submit, a busy batch slot at a flush, the wait for every batch in
  flight, the present). The port's `[ab]` line prints the four per window as `w_sync= w_slot= w_idle=
  w_present=` (ms), and `analysis/abwait.py <log>` reads them per frame, on against off, with standard errors.
  Judge a change that removes a wait by the sum, not by its own bucket: the idle wait taken out of the view
  destroys came back at the present (STATUS, 2026-11-14). The `[vk-slow]` lines of `VK_SLOW_MS` are a
  thresholded sample; their counts do not compare between runs. Batch size is `VK_DRAW_BATCH_MAX` (default
  128 with `VK_ASYNC`, 512 without).
* **A lever's figure in a scripted scene** (2026-11-22): the window sequence is fixed, so in a scene driven by a
  timed script the on and off windows do not hold the same content: five fight runs with no lever read +6.7, +2.2,
  +2.3, +0.2 and +0.1% by plain means, the first with 5.2% fewer draws a frame in its on windows.
  `python analysis/abfit.py [maxw=<n>] <log>...` fits log fps on the lever and log draws per window and prints the
  lever's effect at equal draws beside the plain one (those five runs: +0.8% +- 0.7 pooled). Validate it on null
  runs of the scene first; `maxw=370` leaves out the windows after the bench stops its input. Whole runs cannot be
  compared at all in that fight: three runs of one build on the same settings read 16.0, 21.7 and 26.6 frames a
  second (at 1,601, 1,288 and 1,194 draws a frame).
* **Before probing a scene, test it with no lever** (`GOW_AB=none,1,<start>`, then `analysis/abnull.py <log>`):
  it prints the autocorrelation of frames per window and the on/off difference a pattern reports with nothing
  switched. A scene with a cycle of its own aliases with a periodic pattern: the parked first fight reported
  +-20% with no lever under the old 4 s pattern (STATUS, 2026-11-15). The spread of the null differences over
  the pattern's shifts is the error of one run in that scene; the per-window standard error is too small
  because neighbouring windows are alike. The slow-down levers print the spin they applied per window
  (`rslow_ms=` for `rslow`, `sslow_ms=` for `slow`): a null without that control says nothing.
  A slow-down probe shows what a stage costs when slowed, not what speeding it up gives (STATUS, 2026-11-15):
  judge a stage by a speed-up, and give a width lever (`lanes`) its own control, a timeline with the lever held
  on (`GOW_AB_PERIODIC=1 GOW_AB=lanes,30,<start>` puts window 0 on) read for runs in progress at once.
  A lever of a few percent needs four runs, judged on the mean of the per-run ratios (one run is +-3%).
* **Sampler traps**: `PS3_SAMPLE_HOST=1` prints at most `PS3_SAMPLE_RANKS` buckets per report out of a table of
  8192: with the 400 default, or 4000, the flat tail of lifted code is dropped and its share reads low (14%
  for 17%). Use 8192, check that the bucket counts add up to the module total, and resolve with a large top.
  With all threads sampled the table overflows; hot buckets survive, shares are approximate. `PS3_SAMPLE_MAIN=1`
  together with `PS3_SAMPLE_HOST=1` credits every sample by a stack scan, not by the instruction pointer: use
  `PS3_SAMPLE_MAIN=1` alone. In that mode host code that follows a lifted body in the image is credited to
  that body (an `spu_LS_` name on a PPU thread is this).
* **Stalls**: `python analysis/stalls.py "<logs glob>"` counts them from the `[flip] N at T ms` lines (one per
  ten flips): a ten-flip group that exceeds the median of the thirty around it, per day and by run clock, and
  folds their wall-clock times over a scanned period. `VK_SLOW_MS=<ms>` prints every Vulkan call of the
  backend that takes that long (`[vk-slow] <call> <ms>`): the tool for one outlier call, not for averages.
  `PS3_SAMPLE_MOD=<system dll>` (with `PS3_SAMPLE_HOST=1`) buckets that DLL's samples by address; resolve them
  against its export table (nearest export at or below) to name the system call a thread is blocked in.
  `python analysis/ftsec.py <ftrace>` reads a timeline second by second (flips, kernel threads in runs, EDGE
  runs and their length, the walker's share in passes, fence waits, the main thread's sleeps); runs that
  began before the window started leave no span.
* **Timeline of module runs**: `PS3_FTRACE_MIN_US=1` keeps every module run (one SPU-busy span each, with the
  workload) and every kernel wait; 5 s of the corridor fight is about 270,000 spans. In the text file the
  `a` and `b` fields are hexadecimal (a module run of workload 15 has `b` = `f`); a sweep over the kind 4
  spans gives how many module runs are active at once and each workload's job time a frame.
  The lever `burn` separates pacing from contention: a spare thread spins `GOW_AB_BURN` microseconds (default
  2000) out of about every 5 ms while on, with nothing slowed, and `burn_ms=` shows what it spun. If frames
  fall with it as they do with a slow-down probe of the same spin, the probe measured the machine's load
  sensitivity. A ceiling probe that dropped every draw end was used once (STATUS, 2026-11-15) and not kept:
  do not leave diagnostics in PGO-hot functions.
  The `[ab]` line also carries `flushes=` and `fl_ms=` (batch flushes in the window and the ms spent ending and
  submitting them), and the lever `bmax` changes the draws per batch while the game runs (`GOW_AB_BMAX`,
  default 256, against the configured size). Read medians beside means: single slow submits dominate a mean.
* **Reaching New Game without a person**: a played session writes what the pad gave the title
  (`PAD_RECORD=<file>`, with anchor lines at scene loads). `PAD_PLAY=<file>` replays it; start from the save
  the recording started with, so the menus are the same. On the default seconds clock the replay drifts by
  scene (it met 1-2 of 5 anchors here), which is fine for reaching a scene and not for comparing builds.
* **Repeat draws** (toolkit default off, GoW:A port default on): `RSX_DRAW_REPEAT=1` lets a draw that repeats the
  previous draw's state reuse its resolved targets, textures and constant buffers; `=2` resolves everything as
  before and prints `[draw-repeat-check] repeat differs: ...`. `VK_CB_REUSE=1` reuses the previous draw's uniform
  slices (`VK_DRAW_PROF` counts them). With `ENG_PHASE_STATS` the pipe line counts mergeable and repeat draws, and
  under `=2` a `repeat misses` line lists the registers that broke repeats and the texture paths (M0.98).
  The `fetch repeats in a frame` line counts vertex fetches whose inputs (layout, array and index registers, ranges)
  match an earlier fetch of the same frame, and of those the ones with the same output (GoW:A: 0.002%).
* **Vertex source lifetime** (toolkit, default off): `RSX_VTX_LIFE=<n>` hashes, for every n-th fetched draw, each
  attribute's referenced source range and each index run, re-hashes them when the frame ends and when the next one
  ends, and prints `[vtx-life]` every 60 s: how many ranges changed by each point. It answers whether a GPU could
  read vertex data straight from guest memory. GoW:A: no, most of the data is rewritten within the frame (STATUS, x244).
* **Vtable decoder skipped** (toolkit default off, GoW:A port default on): `GCM_LEGACY_SKIP=1` passes only 0x50,
  0x104, 0x180, 0x1A4 and 0x1D6C-0x1D74 to `rsx_process_method` while the engine draws and no vtable backend is
  registered; its first-N logs (`[RSX] CLEAR_SURFACE`, draw logs) stop. `RSX_TRACE` turns it off (M0.97).
* **Pipeline answer reused** (toolkit default off, GoW:A port default on): `RSX_PIPE_CACHE=1` returns the previous
  draw's pipeline when every input of the lookup repeats; `=2` also runs the full lookup on each hit and prints
  `[pipe-cache-check] hit differs` lines. With `ENG_PHASE_STATS` the `[eng-stats]   pipe:` line counts memo
  outcomes, inputs equal to the previous draw's, distinct fragment-program addresses, cache hits/checks, and the
  `tex:` line gains `p.get`, `p.fill`, `p.reseed`, `h.sparse` and `h.full` (M0.96).
* **Draw state not set twice** (toolkit default off, GoW:A port default on): `VK_STATE_SKIP=1` keeps the pipeline and
  dynamic state a command buffer already holds from the previous draw (M0.93).
* **Vertex decode on the GPU** (toolkit, default off): `RSX_VTX_GPU=1` decodes consecutive-element draws with a
  compute pass; `=2` also fetches on the CPU and compares (`vtx-gpu 60s: ... checked N, M differ`), and
  `[vtx-gpu] 60s declined: ...` counts why draws stay on the CPU (M0.94).
* **Descriptor sets reused** (toolkit default off, GoW:A port default on): `VK_UB_DYNAMIC=1` makes the uniform
  bindings dynamic and binds the previous set again when views and samplers match; `VK_DRAW_PROF` prints `sets
  reused` (M0.93).
* **NV3089 copies kept on the GPU** (toolkit default off, GoW:A port default on while MLAA is HLE): `RSX_BLIT_SHADOW=1`
  copies an unscaled blit out of a colour surface into a GPU strip and assembles strips into the texture that
  reads them; guest memory is not written. `=2` keeps the guest copy and prints `[blit-shadow] 60s: ... checked N, M
  with differences`; `NV3089_GATE=<file>` logs every blit's geometry while the file exists (M0.92).
* **Colour snapshots in the batch** (toolkit default off, GoW:A port default on): `VK_SNAP_BATCH=1` records the copy
  of a target a draw samples while drawing into it into the open batch, with no wait for the GPU (M0.91).
* **Colour target read as Y16_X16_FLOAT** (toolkit default off, GoW:A port default on): `RSX_C2RG16=1` regroups it on
  the GPU instead of storing it to guest memory; `=2` does both and prints `[c2rg16] 60s: ... checked N, M with
  differences` (M0.90).
* **Vertex range instead of dedup** (toolkit default off, GoW:A port default on): `RSX_REMAP_RANGE=1` gives a draw on one base_index whose
  ids span at most half its references the whole id range (unique k = lowest id + k) instead of first-use dedup;
  unused vertices inside the range are fetched too (M0.89).
* **Walker fast paths, off for A/B** (toolkit, all default on, each read once): `RSX_REMAP_FAST=0` dedups a draw's
  vertex references through the old hash table (every draw hashed, probing a table sized for the largest draw seen)
  instead of the direct table / per-draw table; `RSX_VP_HASH_CACHE=0` re-hashes the vertex program byte by byte for
  the pipeline key on every draw instead of remembering the hash by content; `RSX_GUEST_READ_FAST=0` makes a surface
  readback into guest memory count non-zero pixels for the pass dump again even when no dump runs, and convert rows
  in place before copying; `RSX_TEXHASH_LANES=0` uses the single-chain texture content hash. All four give the same
  frames; setting all four to 0 is the previous walker.
* **Profile one SPURS workload**: `PS3_SAMPLE_WIDS=<w>[,<w>...]` (with `PS3_SAMPLE` / `PS3_SAMPLE_HOST`) keeps
  only samples of SPURS kernel threads that are running one of those workloads at that moment. Workloads share kernel
  threads, so without it the audio workload (wid 8) and the EDGE ones (15-17) land in the same buckets.
* **Time inside a system DLL**: `PS3_SAMPLE_MOD=ntdll.dll` (one module) also buckets that module's samples by RVA
  (`[samp] modrva ntdll.dll+0x...`); resolve them against the DLL's export table, nearest export at or below. This is
  how the `longjmp` unwinding was found (M0.64). `SPU_LONGJMP_UNWIND=1` brings the unwinding jump back.
  Each such sample is also unwound to the first frame in the exe (`[samp] modcaller rva 0x...`, resolve against the
  link map): which code calls into the DLL. That found an uncached `getenv` in `spu_run_with_halt`.
* **SPU indirect-branch dispatch cache** (M0.79): `PS3_SPU_IBC=0` turns it off, to check whether a dispatch bug comes
  from the cache. It is also off whenever `SPU_IBCOV`, `SPU_IB_STATS`, `SPU_POLLTRACE`, `YDKJ_POLTRACE`,
  `SPU_JOBTRACE`, `SPU_JOBEXEC` or `LBP_HLE_JOBDONE` is set, and while job capture or replay runs, so those traces
  see every dispatch. Since M1.01 a cache hit is served by a small `spu_indirect_branch` with no frame; anything
  else goes to `spu_indirect_branch_slow` (the full resolver), so a host profile splits the two.
  `SPU_IBC_COUNT=1` prints `[ibc-count]` every 4M dispatches: hit, notry (cache not tried), miss, and on the slow
  path which lookup answered (code slot, task, overlay, image, WWS module match, none) and fills. It sends every
  dispatch down the slow path, so use it for rates and shares, not for timing. `SPU_IBC_COUNT_WIDS=<w>[,...]`
  counts only dispatches made while the kernel runs those workloads. `SPU_LOCKLINE_STATS=1` prints `[lockline]`
  every 65536 contended acquisitions of the global SPU lock line: process-wide acquisitions, total and longest
  wait since the last line. A wait over 5 ms also prints `[lockline-long] <QPC s> waited <ms>: waiter tid <host>
  rva 0x.., holder tid <host> rva 0x..` (the first 200); the RVAs are return addresses into the code that took
  the lock -- add 0x140000000 and look the address up in the build's `MyGameRecomp.map` (the same build's map).
  Each `[lockline]` line is followed by `[lockline-ra] coh_ctxs <n>, <k> acquisitions by site: 0x<rva>=<count>
  ... other=<count>`: the length of the reservation-holder list (`s_coh_ctxs`, which every notifier walks) and the
  top twelve call sites that took the line since the last report (all acquisitions, contended or not).
  `SPURS_RCSTORE_LOG` lines carry host and guest tids, which names a PPU holder. Since M1.02 a waiter sleeps
  (`Sleep(1)`) after ~1 ms of spinning; `SPU_LOCKLINE_SLEEP=0` restores the plain spin. `SPU_EVACK_LOCK=0`
  lets `SPU_WrEventAck` skip the line (correct, but worse tails under load: STATUS M1.03). The port runs its
  process above normal (`GOW_PROC_PRIO=0` leaves the class alone); a harness that sets the class after launch
  must use AboveNormal, or it undoes that.
* **Before reading a run as a regression**: check its `_cpu.txt` (cpuwatch) for other programs; x290 "never
  left the opening" because other sessions were compiling (host at 100%), and the rerun was normal.
* **A/B protocol for a frame-rate claim** (M1.02 on):
  - Both arms are the same exe with the change behind an environment switch where possible (a second exe changes
    code layout too). Run one warm-up instance first and discard it, then alternate arms (old new new old).
  - Report two columns: quiet (nothing else running; host under ~10% before the run, checked with two process
    samples a few seconds apart) and loaded (`burn.py 2` plus the pad masher, the recipe above). A change that
    only helps one column says so. A quiet column measured while someone uses the PC is not a quiet column: mark
    it owed instead.
  - Read each run's `_cpu.txt` before its number. A run with another program over ~0.5 core that the other arm
    did not have is void, not a data point. In `_cpu.txt`, the `perf=` list is a performance-counter value read
    at the instant of the watcher's own WMI query, so WmiPrvSE and powershell there are mostly the watcher itself
    (~2 and ~1.3 cores with no game running). Since 2026-11-02 22:30 the watcher leaves them out. Average a
    process over the run from the Get-Process list after `perf=` (the same names appear in both lists; count
    them once).
  - Harness scripts that set the game's priority class after launch use AboveNormal (the port's own default).
  - A single loaded run carries about +-15% noise here. An effect below ~5% is out of reach in game: time it in
    the job lab instead (pinned replay of `work/jobcap4`, sum of per-job minimums, EDGE_NATIVE.md), where one
    build repeats within ~1%.
  - A change to how often or where the lock line is taken also needs a tail test, not just a profile share. Run
    the same exe with an env switch, under an oversubscribed host (`burn.py 5`), L N N L, and compare the
    `[lockline-long]` count and maximum. M1.03 cut acquisitions by 28% and looked better in the profile, but it
    was reverted on this test.
  - Same-exe, same-env quiet runs spread ~10% in game frames/s (x316/x317: 11.83 / 12.72 / 13.08 over 360-480
    s). For a lever of 3-6%, make the primary metric a per-stage time per frame from a short `PS3_FTRACE` window
    in each arm (walker drain ms, SPU busy ms, main-thread blocked ms; `tools/ftrace_report.py`), or pair
    same-spot windows as in x193. Frame rate is then the secondary column.
  - The still scene (no pad input after the menu: the player stands at the bench checkpoint) has the same
    ~+-10% run-to-run spread in game frames/s as the corridor (x328-x331), and the middle arms of one A B B A
    sequence can lose ~10% whatever they run. For runtime changes (dispatch, channels, coherency) measure the
    per-symbol share on the threads the change touches: `PS3_SAMPLE=1 PS3_SAMPLE_HOST=1` with
    `PS3_SAMPLE_WIDS=<wids>`, resolved per thread (it repeats within ~0.5 points of share).
  - A causal probe that spins (`RSX_SLOW_PCT`, `SPU_SLOW_PCT`) also adds host CPU. Correct it with a control arm
    that burns the same number of cores (`burn.py N`): one busy core cost 6.5% in x317, so `SPU_SLOW_PCT=25`
    (~1.1 extra cores) loses about half its drop to contention.
* **Is the RSX walker the limit?** (M0.80): `ENG_PHASE_STATS=30` prints, every 30 s, the walker's time in methods
  and in draw ENDs split by phase (fetch, pipeline, textures, index build, backend). `RSX_SLOW_PCT=<n>` busy-waits
  n% of every walker pass: if frames/s falls by about n/(100+n), the walker is binding. `SPU_SLOW_PCT=<n>`
  (2026-11-03, diagnostic, default 0) is the SPU side: each SPURS kernel thread busy-waits n% of each module run;
  `SPU_SLOW_WIDS=<w>,...` (2026-11-06) limits it to those workloads, to tell which SPU chain paces the frame (x377).

* **In-run causal probes** (port levers, 2026-11-08):
  - `slow`: `SPU_SLOW_PCT` for the wids in `SPU_SLOW_WIDS`, `GOW_AB_SLOW=<pct>`, default 20.
  - `rslow`: walker passes, `GOW_AB_RSLOW=<pct>`, default 20.
  - `mslow`: the flip-requesting thread busy-waits `GOW_AB_MSLOW=<us>`, default 3000, at each flip request.

  A stage that fully paces the frame adds n/(100+n) of frame time (pct probes) or the whole wait (`mslow`).
  The `slow` and `rslow` levers busy-wait, so they also load the host: run `burn` at the same dose in the
  same chain and set it beside the probe (2026-11-23, standing scene: 500 ms a second of `burn` cost 1.3%
  and 2.3%). Size a dose in ms a second, not in percent: the `[ab]` line prints what was added (`sslow_ms`,
  `rslow_ms`, `burn_ms`), 20% of a small workload is too little to read (73-194 ms a second showed nothing
  against a null of +-0.9%), and 100% of a large one overshoots (a path that is not critical becomes so when
  doubled). Put a `none` run in every chain as the reader's null. `mslow` tests slack at the flip, not pace:
  a null there says the thread had that much slack, and `analysis/abwait.py` shows whether one of its waits
  absorbed it. In a fight the scene changes under the lever: read with `analysis/abfit.py`.
  `burn` waits on the pause instruction, as the levers do: it is the control for their spin and says little
  about what a thread of real work beside the game costs (2026-11-23: a full thread of `burn` raised the EDGE
  time a run by about 2%, two threads of a tight integer loop in other processes by about 9%). For that, run
  a compute load on a wall-clock schedule (on for 10 s, off for 10 s), print the wall clock before the run,
  label the `[ab]` windows by it and drop the window on each switch and the second after it.

**In-run A/B** (`GOW_AB=<lever>,<window s>,<start s>`, port `main.cpp`): from `<start s>` the lever is switched window by window in a fixed
pseudo-random order (the old order on, off, off, on with `GOW_AB_PERIODIC=1`) and each window prints `[ab] lever= w= on= frames= secs=`. Levers: `icall` (`g_ppu_icall_fast`), `dma`
(`g_spu_dma_diag`), `wws` (`g_spurs_wws_native`), `vol` (`g_eng_volume_inplace`), `none` (the noise floor). Each window also prints the EDGE module runs, how many were native and `us_run=`; for a lever on the SPU side that figure resolves about 1%, where frame time under load does not. `draws=`, `us_draw=` and `rsx_busy=` are the same for the walker: guest draws, time in FIFO passes per draw (no lock wait, no `RSX_SLOW_PCT` spin) and the share of the window in passes; `passes=` and `words=` count FIFO passes and words. `GOW_AB=ibc,...` sets the SPU indirect-branch cache size in-run (`spu_ibc_set_size`, `GOW_AB_IBC=<n>`, default 4096 against 512). `GOW_AB=lanes,...` sets lanes per workload in-run (`g_spurs_lane_ovr`, `GOW_AB_LANES=<wid>=<n>[,...]`, default `11=2`). `SPURS_WWS_REUSE_ANY=1` lets the driver reuse any reusable code buffer of 8-128 KB, not only EDGE's 0xD000 (`GOW_AB=reuse,...` flips it). `GOW_AB=wwsx,...` flips the native driver on the lists in `GOW_AB_WWS=<wid>,...` (default 2,3,7,9-13) and times their module runs as `us_run=`. `GOW_AB=wws8,...` flips the native driver on wid 8 only, and then `us_run=` times wid 8's module runs. `GOW_AB=nap,...` sets the kernel threads' pause (`g_spurs_nap_us`, `GOW_AB_NAP=<us>`, default 200). `GOW_AB=idle,...` sets the walker's `GOW_IDLE_WAIT` (`GOW_AB_IDLE=<n>`, default 2 against 0). `SPURS_NAP_READY=<s>` prints, of the passes after a pause, how many saw each workload the thread may run ready with a lane free. `GOW_MAIN_PROF` also lists the chains of the last quarter of a game frame (`late`), and a `PS3_FTRACE` DRAIN span has b = 1 when the pass stopped on a park. `GOW_AB=pause,...` flips `ppu_spin_pause` (`GOW_AB_PAUSE=<n>`, default 16). `GOW_AB=fifo,...` flips the FIFO argument fast path (`GCM_FAST_ARGS=0` turns it off, any FIFO debug gate bypasses it). Host sampler on: the walker reads about 20% slower, so walker figures come from sampler-off arms, and `[samp] tidmod <tid> <module> <n>` splits a thread's samples by module. `us_run=` only serves as a host covariate for a probe that leaves it alone; a walker probe lowers it (x392). `scripts/abreport.py <log>` gives the on-off difference per on,off,off,on block, in
ms per game frame, with quartiles. Only for a switch that can change while the game runs; run `none` first.
  SPU dispatch (2026-11-04): `SPU_IBC_COUNT=1` (`SPU_IBC_COUNT_WIDS=<w>,...` to filter) prints `[ibc-count]` and
  `[ibc-miss]` (the most-missed pc/image/overlay targets with misses and cache fills; it forces the slow path, so
  frame rates mean nothing); `PS3_SPU_IBC_SIZE=<n>` sizes the per-thread dispatch cache (default 512);
  `PS3_SMC_STATS=1` prints `[smc-stats]` every 10 s: microstepper calls a second, cycles a call, busiest entry pcs
  (the WWS interrupt stubs at `0x3FEC0`); `PS3_OVL_SIG_SCAN=1` restores the linear overlay-signature scan.
  Run both against a `burn.py` control arm (see the A/B protocol). Lift-time `PPU_SPIN_LABELS=<addr>,...`
  (toolkit 336ce82e) puts `ppu_spin_hint()` at those guest addresses; run-time `PPU_SPIN_PAUSE=<n>` (default 0,
  a no-op) runs n pause instructions there. It is for the main thread's job-list polls (`0x466EB8`, the head of
  `00466E38`'s counter loop, and the entry of `00416338`), so their spinning leaves more of the core to the
  hyperthread sibling. Per-thread host CPU:
  `RSX_PIPE_FAST=0` (M0.81) brings back the per-draw linear pipeline scan and fragment-program walks, to check whether
  a pipeline mix-up comes from the index or the memo. `VK_DRAW_PROF=<s>` splits the Vulkan draw into lookup,
  descriptors, copies, recording and flush per draw, and counts render passes; `VK_PASS_MERGE=1` (toolkit default off, GoW:A port default on since M0.89) lets
  consecutive batched draws share one. `scripts/thrsnap.ps1` diffs `Get-Process` thread times between two moments of a run.
* **Sub-millisecond sleeps** (M0.80): the port sets `PS3_USLEEP_WAIT_US=500`, so a guest `usleep` of 500-999 us
  waits on a high-resolution timer instead of spinning; `0` brings the spin back for every sub-ms sleep.
* **SPU channel wakeups** (M0.82): `spu_ch_wake` passes through the waiter's `ch_wait_lock` before waking it, so a
  wake can no longer land between the waiter's test and its sleep and leave it on the 10 ms re-poll (upstream PR
  #619's first fix). `SPU_WAKE_LOCK=0` skips it.
* **What a main-thread poll waits for** (M0.83): read the polled address off the lift (the base register's
  constant), dump the pointer with `GOW_LLE_DUMP=<s> GOW_LLE_DUMP_EA=<hex>` (12 rows of 16 bytes, three times 5 s
  apart), watch the target with `GOW_LLE_WATCH=1 GOW_LLE_DUMP_EA=<hex>` (every byte change of 0xC0 bytes, 1 ms
  polling), then `SPU_ATOM_EA=<hex> SPU_ATOM_PUTONLY=1` (which SPU image/pc does the atomic store) and
  `SPU_ATOM_WIDS=<s>` (which workload). `GOW_GUARD` saw no write on a heap page that both the PPU and the SPUs
  write, so do not rely on it for these.
* **Benchmark scene**: the corridor after the prison, reached at ~270 s with `PAD_STICK="128,128,255,128,170,700,400"`
  (right-stick flicks every 400 ms pass the dodge tutorial) plus `scripts/pad_masher.sh 170 700 <file>` feeding
  `PAD_FILE=<file>` (the attack tutorial); measure 360-690 s. The older 360-720 s numbers are the dodge-tutorial loop,
  about twice the gameplay rate.
* **Record and replay a person's route**: `PAD_RECORD=<path>` writes what the title is given on port 0, one line per
  change: seconds since the first read, buttons (the `PAD_SCRIPT` mask), the four stick axes, guest flips.
  `PAD_PLAY=<path>` replays such a file from the same save (buttons OR-ed onto the live pad, sticks replaced);
  `PAD_PLAY_CLOCK=flips` follows the flip column instead of seconds. Neither clock tracks the game exactly: replayed
  by seconds, a 340 s recording from New Game reached the same spot in 4 of 7 runs (a run that goes faster or slower
  than the recorded one presses the tutorial prompts at the wrong moment); by flips it did not, because loading
  screens take a different number of flips each run. Good enough to reproduce a bug a player hit.
  * **Anchors (2026-11-12).** Each autosave is a point that is the same in the recorded session and in a replay.
    `PAD_RECORD` writes a line `@ <seconds> <flips>` for it; `PAD_PLAY` moves its clock to the k-th `@` line when the
    replay's k-th autosave happens and logs `[cellPad] PAD_PLAY anchor k: replay at .. , recording at ..`. A
    recording made before that gets its `@` lines from the session's log: `analysis/pad_anchors.py <log> <pad> <out>`.
  * A replay read also takes the due lines one button change at a time, so a press shorter than the gap between two
    reads is not skipped.
  * What that reaches (the 11.5-minute recording of 2026-11-10, replayed from New Game, r2-r4): without anchors the
    replay reached the second autosave 10 s late or early and then sat in the first fight's "press square or
    triangle to attack" prompt for five minutes; with anchors alone it still did (r3a). The run that passed (r4a)
    changed two things at once: the reads that no longer skip short presses, and square presses added to the
    recording's quiet stretch after the person's own
    (`analysis/pad_mash.py <pad> <out> <from s> <to s> <buttons hex> [period]`). Which of the two did it is not
    separated; the likely reading is that the prompt came up later than in the recording, after the person's
    presses had ended. In r4a the third autosave came at 246 s (recorded: 260 s) and the stretch before it took
    98 s against 102 s recorded.
  * What it does not reach: the corridor fight after that. Enemies and gates need a reaction; replayed blind, the
    character ends up against a wall and the fourth autosave never comes (r1a from the checkpoint, r4a from New
    Game). A scripted way to the arena fight is still missing.
  * `PAD_PLAY_CLOCK=flips` from boot is no use even with anchors: menus and loading screens count flips at another
    rate and the replay never got its first autosave (r3b).
* **Controllers**: the port builds cellPad with `-DPS3RECOMP_PAD_SDL2=ON` (`scripts/cfg.bat`): SDL2's game-controller
  backend, so a DualSense or DualShock 4 works (they are not XInput devices; XInput pads work through SDL2 too).
  Without a controller, the keyboard drives port 0 while the game window has the focus: arrows = d-pad and left
  stick, Z/X/A/S = cross/circle/square/triangle, Q/W = L1/R1, 1/2 = L2/R2, Enter = START, Tab = SELECT.
  - The save matters: the run that first got through (x109) let the game autosave a checkpoint into
    `BCUS98232-PROFDATA-0`, and since then the menu's first entry is "Continue Game", so every later run (all the
    corridor numbers, x110 on) starts from that checkpoint, not from the opening. A run that reaches the next
    checkpoint would silently move every following run's start, so the harness keeps a copy of that save and
    restores it before each run; the frame dumps of each A/B arm are checked to show the same place at the start
    and end of the window.
  - From 2026-10-28 the masher stops at 300 s (`scripts/pad_masher.sh 170 300 <file>`, flicks still to 700 s). With
    attacks to 700 s, builds at ~11 game frames/s sometimes won the fight inside the window, and the door's unlock
    effect (an orange glow spreading over the door and walls, then a round seal) or the next area changed the scene
    mid-measurement. With attacks stopped, Kratos stays by the door, alive, from ~250 s to the end: two runs of the
    same build gave 11.70 and 11.72 (x146, x147). This scene has less combat than the earlier window, so its numbers
    are not comparable with the 10.7-11.6 series before it.
* **Before trusting a timing** (2026-10-28 lessons; the same exe went from 11.4 to 0.6 game frames/s on a busy host):
  - Free space on the work drive: at 7 GB free (the frame dumps had grown to 91 GB) every run was ~25% slower,
    boot included. The harness now warns under 20 GB; prune old `work/frames/<tag>` dirs. On 2026-11-23 the
    dumps filled the drive during a chain: the logs were cut short while every run still ended normally, and
    the warning had been hidden all day by the chain's output filter. Keep `WARNING` in any filter over a
    chain's output, read the free space before each chain, and remove a block's frame folders once it is
    read. That day the standing level of one scene did not differ between a nearly full and a pruned drive
    (about 5% resolution, runs 1.5 h apart), so the ~25% above is not a constant; check, do not assume.
  - Host load with the game closed: the processor total should be ~10%. `Get-Process` CPU misses protected and
    system processes; `Win32_PerfFormattedData_PerfProc_Process` and `..._PerfOS_Processor` (privileged time) show
    them. A run-long log of both every 30 s beside each A/B (a PowerShell loop) tells a slow arm from a busy host.
  - Compare the flips at 60 s (boot and intro, no gameplay): far below ~3600-4000 means the host, not the build.
  - Frame dumps of both arms at the start and end of the window must show the same place.
* **Harness instrumentation**: `work/ab_exe.sh` sets `SPURS_PM_PROF=60` (and `GOW_MAIN_PROF`), which times every SPU
  channel read/write with two `QueryPerformanceCounter` calls, ~5% of EDGE time. A/B comparisons stay valid; absolute
  numbers are a bit pessimistic. `NOPMPROF=1` runs without them (no `[pm-prof]`, so no EDGE ms/job).
* **Indirect branches**: `SPU_IB_STATS=1` prints, every 20 s, how many indirect branches the SPU dispatcher resolved
  and the 24 most frequent by (workload, image or resident overlay, target, link register).
  `SPU_IB_STATS_WIDS=15,16,17` counts only those workloads.
* **Relocatable copies by content**: `SPU_RELOC_ADOPT=0` turns off the runtime's adoption of relocatable-code copies on an unresolved
  target (`spu_reloc_adopt`, `runtime/spu/spu_channels.c`, toolkit). With it on, a `[spu-reloc] adopted image ... at LS ..., <n> of <span>
  bytes` line marks the first adoptions and each power of two after. `SPU_INTERP_MISS=1` shows what is left to the interpreter.
* **SPU job capture**: `SPU_JOB_CAPTURE=<dir>` writes one file per policy-module job, `job_<wid>_<seq>.bin`: LS and
  GPRs at entry, then every GET/PUT (with the bytes), GETLLAR/PUTLLC/PUTLLUC line, channel read, JobApi dispatch,
  and LS and GPRs at the end. `SPU_JOB_CAPTURE_WIDS` (default `15,16,17`), `SPU_JOB_CAPTURE_N` (default 100, all
  threads), `SPU_JOB_CAPTURE_T0=<s>` (skip boot), `SPU_JOB_CAPTURE_EVERY=<k>` (keep one job in k: a
  sample spread over minutes and workloads instead of one burst), `SPU_JOB_CAPTURE_IMG=<image>` (keep only jobs whose
  resident module is that image: a workload that alternates modules otherwise aliases with `EVERY`). One `[jobcap]` line per job. `analysis/jobcap_dump.py <file> [-v]`
  prints a file. Format: `runtime/spu/spu_channels.c` (toolkit), see `docs/EDGE_NATIVE.md`. Captures hold game data:
  keep them under `work/`. Version 2 adds the context state block, interrupts taken and `rchcnt` values; replay
  refuses version 1.
* **SPU job replay**: `SPU_JOB_REPLAY=<dir|file>` makes the exe re-run those captures on the lifted code and exit,
  before the ELF loads (no PPU, RSX or SPURS threads; about 2 s for 200 jobs). GETs, atomics, channel reads and polls
  come from the transcript; PUTs and the final GPRs/LS are compared. One `[replay] job_... PASS|FAIL <ms>` line per
  job (a FAIL names the event index, recorded vs issued, pc and recent hops, or the first differing byte), then
  `[replay] N/M jobs identical`; exit code 0 only when all are. `SPU_JOB_REPLAY_REPEAT=<n>` runs each job n times and
  reports the median: the timing tool for native EDGE stages. Toolkit `runtime/spu/spu_job_replay.c`. The exe still
  takes the ELF path as its argument (it prints its usage and exits with 2 without it), though the ELF never loads.
* **Job lab build**: capture, replay and the job timer exist only in an exe configured with
  `-DPS3RECOMP_SPU_JOBLAB=ON` (toolkit CMake option, default off). Without it the hooks compile to nothing (their
  run-time checks cost 1.1% level fps with the env unset), `SPU_JOB_CAPTURE` is ignored and `SPU_JOB_REPLAY` says
  so and exits. Lab exes are staged as `build_runLab`; production builds stay off. `work/buildlab.sh <dest>` builds one into `build_<dest>` (copying `build_runLab` for the DLLs when the directory is new) and rebuilds production afterwards; `LAB_LIFT="<lift dir> <file>"` swaps in another lift for the lab exe only (the pilot in LIFTER_CODEGEN.md used it). Toggle with
  `cmake -S work/port -B work/port/build_v017 -DPS3RECOMP_SPU_JOBLAB=ON|OFF` (only runtime files rebuild).
* **Do job runs read the same data from frame to frame** (lab build): `SPU_JOB_HASH=<s>` with
  `SPU_JOB_HASH_FRAME=<hex ea of a guest frame counter>` (required; GoW:A `975888`). For every policy-module run
  that enters a job it hashes what the run GETs from main memory (sizes and bytes, no addresses): the GETs before
  the job's entry that land at LS 0x4000 or above (code and the data the load commands name), those below (the
  module's own records), and the GETs the job makes itself. Every `<s>` seconds, per workload:
  * `[job-hash] N s wid W: runs R | repeat a run 1-8 frames back: buffers P% ..., buffers and in-job GETs P% ...,
    with control data P% | buffers X KB/run | runs with in-job GETs G%`: runs whose whole input equals that of a
    run of the same workload in one of the 8 frames before.
  * `[job-hash]   wid W GETs one by one, in-job ones included: ...`: each GET looked up by itself (no workload
    id in the key): seen in one of the 8 frames before, first seen earlier in this frame (another job of the
    frame loaded the same bytes), or not seen; by count and by bytes, with the bytes of GETs of 4096 or more
    (code chunks mostly) apart.
  * `[job-hash]   wid W runs by what is new in them ...`: with `SPU_JOB_HASH_DESC=<size>[,<size2>]`, where
    `<size>` is a per-run descriptor buffer to leave out and `<size2>` one block the jobs of a frame share:
    runs with nothing new, with only that block shared within the frame, with other frame-shared buffers, with
    data not seen before. `[job-hash]   wid W by size (count / shared within the frame / not seen)` lists the
    frequent sizes.
  * `SPU_JOB_HASH_FRAMES=<n>[,<t0 s>]` adds one `[job-hash-frame]` line per frame; `SPU_JOB_HASH_DIFF=<size>[,<size2>]`
    keeps the buffer of that size per job identity (the hashes of the run's other buffers, `<size2>` left out
    too) and, when the identity comes back 1-8 frames later, counts which 4-byte words differ and prints six
    example pairs (game bytes: for the private log only).
  Run it with `SPURS_WWS_LOAD=1`: the default mode's code-buffer reuse fetches only a buffer's tail, so the same
  job would hash differently by what ran before it. "First seen earlier in this frame" says another job had the
  same bytes, not what they are.
* **Does the same job write the same output a frame later**: capture a little over two frames of consecutive
  jobs (`SPU_JOB_CAPTURE_N=3600` in GoW:A, about 2 GB) and run `analysis/jobpair.py <capture dir> [min gap] [max
  gap] [min shared blocks]`. It pairs captures with the same entry, overlay and PUT/GET sizes whose sequence
  numbers are about one frame apart and that share 256-byte blocks of the start local store held by only 2 to 4
  captures (a job's own streams; leftovers of earlier jobs make a position-by-position comparison useless), then
  compares the PUT payloads: identical pairs, share of differing bytes, what the differing words look like, by
  PUT size.
* **Function boundary probe** (job lab): `analysis/spu_fnprobe_lift.py <lift.c> <out.c> <fn> [callees...]` wraps
  one lifted function in `spu_fn_probe` (toolkit `runtime/spu/spu_fn_probe.c`) and routes its and the listed
  callees' LS reads. Build it with `LAB_LIFT="<lift dir> <out.c>" sh work/buildlab.sh <dest>` (relative path for
  out.c; the production lift goes back before the production rebuild). Then `SPU_JOB_REPLAY=<dir>
  SPU_FN_PROBE=<fn>` prints `[fnp] <fn> <job> #<call> <us> us  r3..r10=...  r1=  wr=<ranges>  rd=<ranges>
  gpr=<changed>` per call in each job's first run; `SPU_FN_PROBE_SAVE=<dir>[,<n>]` saves entry/exit GPRs+LS per
  call (`fnp_*.bin`, game data).
* **Native EDGE loops** (`port/gow_edge_native.c`, docs/EDGE_NATIVE.md): the d935 lift is built through
  `port/gen_edge_native_lift.py`, which adds the switch. `GOW_EDGE_NATIVE`, read once: unset or 1 = native v3, 0 = lifted
  (`GOW_EDGE_V2=1`: v2), 2 = native v1, 3 = check v3/v2 and 4 = check v1 (run native on a copy, then lifted, and
  compare all GPRs and LS at loc EDE8: `[edge-check] N calls checked, M differ`, every 4096 calls and at exit, plus
  the fallback counts; any `[edge-check] call N: ... differ` line is a mismatch, the first four `call N: r34 ...`
  lines are only the layout). `GOW_EDGE_FAULT=1|2` flips one
  LS bit or one r5 bit after the native loop, to show that the gates catch it.
  73E0's region (`loc_79B0`..`81C0`, `port/gow_edge_native_73e0.c`) has its own switch `GOW_EDGE_73E0`: 0 =
  lifted, unset/1 = native v3 (`GOW_EDGE_73E0_V2=1`: v2), 2 = v1, 3/4 = check (`[edge-73e0-check] N calls checked, M
  differ`, every 4096 calls and at exit); `GOW_EDGE_73E0_FAULT=1|2` flips one LS bit or one r60 bit. `GOW_EDGE_73E0_V4=1|2` runs the
  packed loops' speculative iterations on the runtime's SPU_FP_DAZ rule (2: the +0 step only where bits are read);
  it needs the SPU thread's float mode (round toward zero, FTZ, DAZ: checked at every region entry, else v3 for
  that call) and prints `[edge-73e0] self-test of the v4 ops against the 4-lane helpers (MXCSR ...): 0 of N kept
  ops differ` at mode init, switching itself off if that count is not 0. Lab switches: `GOW_EDGE_73E0_V4=3` draws
  v3 / v4a / v4b at random per region entry and prints ticks per iteration for each (`[edge-73e0-alt]`, at exit
  and with the check report), the way to time them on a busy host; `GOW_EDGE_73E0_V4_REJECT=N` redoes every Nth
  kept v4 iteration exactly (to exercise that path under check mode).
  The other module stages have the same option (2026-11-22): `GOW_EDGE_V4=1` (E550), `GOW_EDGE_F538_V4=1`,
  `GOW_EDGE_D640_V4=1`, `GOW_EDGE_A880_V4=1`, `GOW_EDGE_6AC8_V4=1` (`=3`: the rule drawn per call, `..._V4_REJECT=N`),
  each with its own self-test line and MXCSR guard. With any v4 option set a stage prints `[edge-<stage>-alt]
  v3|v4: N calls; ticks per call` at exit and with its check report: read it to see which rule the calls really
  took (the check lines do not say). `GOW_EDGE_V4_HOLD=1` holds every stage's v4 (v3 runs) from the start;
  `GOW_AB=v4,<window s>,<start s>` flips that hold in a running game (on = the options as set). Several check
  modes may run at once (each compares its own region); on the fight save a check mode on E550, f538, d640,
  a880 or 6ac8 slows the walk into the arena and the arena's cinematic then never starts (see "Reproducing
  the arena state that does not play" below), so check those stages on a job
  capture of the fight instead (`SPU_JOB_CAPTURE` with `SPU_JOB_CAPTURE_T0` past the fight's start and
  `SPU_JOB_CAPTURE_EVERY`, lab exe, then `SPU_JOB_REPLAY` with the check modes).
  D640's two loops (`loc_D92C` triangle culling in D640, `loc_D4DC` vertex transform in D250,
  `port/gow_edge_native_d640.c`) share `GOW_EDGE_D640`: 0 = lifted, unset/1 = native v3 (`GOW_EDGE_D640_V2=1`: v2),
  2 = v1, 3/4 = check (`[edge-d640-check] D92C: N calls checked, M differ` and the same for D4DC);
  `GOW_EDGE_D640_FAULT=1..4` flips an LS bit (1 D92C, 3 D4DC) or a register bit (2 r5 in D92C, 4 r24 in D4DC).
  General6's Perlin noise (job module a67e `4930`, `port/gow_a67e_noise.c`) has `GOW_A67_NOISE`: 0 = lifted,
  unset/1 = native, 3 = check (`[a67-noise] check: N calls checked, M differ, K skipped`, every 2^20 calls and at
  exit; a call that leaves through a trampoline is skipped).
  A880's loop (`loc_A950`, `port/gow_edge_native_a880.c`) has `GOW_EDGE_A880`: 0 = lifted, unset/1 = native v3
  (`GOW_EDGE_A880_V2=1`: v2), 2 = v1, 3/4 = check (`[edge-a880-check] N calls checked, M differ`);
  `GOW_EDGE_A880_FAULT=<n>[,<k>]` flips one LS bit (1) or bit 0 of r73 (2) in native run k (default the first).
  F538's loop (`loc_F620`, `port/gow_edge_native_f538.c`) has `GOW_EDGE_F538`: 0 = lifted, unset/1 = native v3
  (`GOW_EDGE_F538_V2=1`: v2), 2 = v1, 3/4 = check (`[edge-f538-check] N calls checked, M differ`);
  `GOW_EDGE_F538_FAULT=<n>[,<k>]` flips one LS bit (1) or bit 0 of r20 (2) in native run k (default the first).
  6AC8's loop nest (outer `loc_6BE0`, inner `loc_6DE0`, `port/gow_edge_native_6ac8.c`) has `GOW_EDGE_6AC8`: 0 =
  lifted, unset/1 = native v3 (`GOW_EDGE_6AC8_V2=1`: v2), 2 = v1, 3/4 = check (`[edge-6ac8-check] N calls checked, M
  differ`); `GOW_EDGE_6AC8_FAULT=<n>[,<k>]` flips one LS bit (1) or bit 0 of r33 (2) in native run k.
  Overlay fragment `edgefrag_7228c0_11150`, function 11430's loop (`loc_11460`, `port/gow_edge_native_o11430.c`,
  hooked at build time by `port/gen_edge_frag_lift.py`) has `GOW_EDGE_O11430`: unset/0 = lifted, 1 = native v3
  (`GOW_EDGE_O11430_V2=1`: v2), 2 = v1, 3/4 = check (`[edge-o11430-check] N calls checked, M differ`);
  `GOW_EDGE_O11430_FAULT=<n>[,<k>]`: 1 the LSB of an output x (only check mode sees it), 3 x's mantissa bit 16,
  2 bit 0 of r9.
* **Job proper vs module run**: in a lab build, `SPURS_PM_PROF` adds `[pm-jobt] w<wid>: jobs= timed= proper=<us>/job
  p50<= p90<= module=<us>/job proper/module=<pct>%`: wall time from each job start to its return to the link (the
  entry bracket's drain return), against the whole module run per job. The rest is the policy module's own work:
  kernel entry and selection, job fetch and staging, completion, interrupts, exit. Read a row only where
  `timed` is about `jobs`: a job that ends by halt or by the next job start is never timed (GoW:A EDGE wids
  15-17 are fully timed; w12 and w14 are not).
* **Targets sampled through guest memory**: with `ENG_PHASE_STATS` set, `[eng-via-guest]` lists each distinct way a
  draw samples a depth or colour target as a texture by storing it to guest memory first (z2guest/s2guest): the
  texture format, the target's format and size (first 32).
* **SPU direct tails**: lifted known-target branches tail-call their target (SPU_DIRECT, toolkit default on).
  `PS3_SPU_DIRECT=0` sends every transfer back through the drain loop's trampoline; the drain-step diagnostics
  (`SPU_LOCKSTEP`, `SPU_TAILRET`, `SPU_PCHIST`, `SPU_STEPTRACE`, `SPU_JOBDRAIN`, `SPURS_PM_FLOW`, ...,
  `SPU_JOB_CAPTURE`, `SPU_JOB_REPLAY`) turn it off by themselves, so they see every step.
* **Depth read as A8R8G8B8 on the GPU**: `RSX_Z2ARGB=1` (GoW:A port default) builds a D24S8 depth target sampled as linear A8R8G8B8
  on the GPU instead of storing it to guest memory. It prints `[z2argb] 60s:` with conversions, textures created,
  failures and backend time. `RSX_Z2ARGB=2` also does the store and compares the texels (`[z2argb-check] 60s: N
  compared, M with differences`). Leave it off when something on the CPU, SPU or RSX reads those guest bytes
  (only the store keeps them current). `[eng-zsnap] refused:` says, once per reason, why a depth snapshot was
  not taken (e.g. `had_write 0`).
* **Who shares which lock line**: `SPU_ATOM_WIDS=<s>` lists, per SPURS workload, the 128-byte lines its atomics
  touch (lines with 100+ hits). `put` counts PUTLLC, PUTLLUC and PUTQLLUC together. `SPU_ATOM_EA=<ea>`
  (`SPU_ATOM_FULL=1`, `SPU_ATOM_PUTONLY=1`) then dumps one line's contents at each write.
* **LS probes and FP check in lifted SPU code**: the port builds its lifted SPU sources with `SPU_LS_PROBES=0` and
  `SPU_FP_CHECK_HOOK=0` (CMake `GOW_SPU_LS_PROBES`, default OFF). `SPU_LS_WATCH`, `SPU_SMC_WATCH` and
  `SPU_LS_LOWREAD` then see only accesses made by the runtime, and `SPU_FP_CHECK=1` checks nothing. Configure with
  `-DGOW_SPU_LS_PROBES=ON` to get both back. That costs ~10-15% per EDGE job (M0.61).
* **SPURS kernel thread priority**: `SPURS_KERN_PRIO=<n>` (toolkit default unset, GoW:A port default 1) passes n to
  `SetThreadPriority` for the kernel threads (0 = normal, i.e. off; 1 = above normal). The `[spurs-kern] ... poll
  thread live` line ends with the level applied. It keeps the frame rate up on a busy host (STATUS M0.99).
* **Walker thread priority**: `GOW_WALKER_PRIO=<n>` (port, diagnostic, default unset) passes n to `SetThreadPriority`
  for the thread that walks the RSX FIFO. Not kept (STATUS M0.99, x257).
* **Heartbeat timer check**: each `[heartbeat]` line (`GOW_HEARTBEAT=<s>`) ends with `sleep1=` (the mean of ten
  `Sleep(1)` calls, ms) and `tres=` (the system timer resolution, ms), to catch the timer falling back to 15.6 ms.
* **Host-side profile**: `PS3_SAMPLE=<ms>` samples every thread's RIP (reports every 10 s: guest functions,
  host modules, per-thread busy/ntdll split). `PS3_SAMPLE_HOST=1` buckets every sample by executable RVA and
  thread instead (lifted SPU job modules and overlay fragments are not in the guest map); resolve with
  `python repo/analysis/samp_resolve.py run.log build_vk/MyGameRecomp.map t<seconds> [top]` (the build links
  with `/MAP`). It prints the top symbols overall and per thread. `PS3_SAMPLE_RANKS=<n>` raises the 400 RVA buckets each report
  keeps (lifted code spreads over thousands). Since M0.61 the sampler keeps thread handles: before, one round took
  ~430 ms whatever the period.
  A top count above 25 also lengthens the per-thread lists. Write watches (`PPU_WDEC`, `PPU_WJUMPBACK`,
  `PPU_WVAL`, `PPU_WWATCH`) are read once; with none set, a guest store skips the watch walk entirely.
* **EDGE cost per job**: `python repo/analysis/pmprof_edge.py run.log...` reads the `SPURS_PM_PROF=60` lines and
  prints the median time per EDGE job (wids 15-17) over the windows where EDGE is busy. Two runs reach the level
  at different times and in different scenes, so frames/s alone is a noisy A/B; this is the steadier number.
* **Frame split (main thread)**: run with `PS3_POLLTOP=60 GOW_HEARTBEAT=30`, then
  `python repo/analysis/frame_wait.py run.log` prints, per 60 s window, the ms per game frame the main thread
  sleeps at `lr=0x003E8388` (the frame's wait for WWS job lists; the policy module `gowpm0` clears the flag at
  `0x0099AAC0` by DMA when the list completes) and the rest (its own work and other spins). Frames per 300 s
  varied +-12% between identical builds; compare these medians instead. Do not compare a run made with
  `PS3_SAMPLE` against one without: the sampler slows the threads it samples.
* **FIFO walker latency**: `GCM_PARK_SPIN_US=<us>` (port default 4000, 0 = off): when the walker stops on a
  self-JUMP park, the frame loop yield-polls that word instead of sleeping its 4 ms tick, so each EDGE segment
  patch is followed at once.
  `GOW_IDLE_WAIT=<n>` (port, default 0) picks the frame loop's wait when no park applies: 0 = `Sleep(4)`, 1 = the
  toolkit's FIFO kick wait (wakes on the next put), 2 = `Sleep(1)`. Untested beyond one run (STATUS, x243).
  `GCM_PARK_TICK_CAP=1` (port, default 0; in-run lever `parkcap`) ends the park spin and that wait when the next
  vblank tick is due. Inside the noise in the corridor fight (STATUS, x450p).
* **Stuck SPURS workloads** (port default `SPURS_PM_HANG=10`; `0` turns it off): `SPURS_PM_HANG=<s>` reports policy-module runs that have not returned after s seconds
  (every 2 s: wid, lane, pc, lr, r3..r5, event status/mask, interrupt enable, list-stall status, srr0, LS words at pc,
  then the tag mask, last tag status and every parked stall-and-notify list). Lifted SPU code updates pc only on
  cross-function branches, so pc names the last function entered, not the exact instruction. The port runs all of
  an instance's modules on one host thread: one stuck run stops every workload (`[spurs-pm] poll` lines stop).
  A `[SPU] more than N contexts hold an MFC engine` line means contexts share tag state: fix that first;
  `SPURS_WINFO_LOG=1` logs what `cellSpursGetWorkloadInfo` returns (contention/readyCount changes per wid).
* **SPU DMA lists / interrupts**: `SPU_LIST_TAG=<n>` traces list ISSUE (with the first two elements and LS word 0),
  stall ACKs and tag updates for tag n, and reports any DMA during a PM run that changes LS word 0 (the WWS
  interrupt vector), dumping the whole LS to `ls_vector_clobber.bin` on the first change. `[spu-int] ... is no
  branch -- not taken` means the vector was overwritten.
* **Lifter regression to remember**: callee-saved restore folding (`_cs_N`) must never apply to a mid-function
  spill/reload pair; if a function computes garbage right after a reload from the stack, check its lifted C for
  `ctx->gpr[N] = _cs_N` at that point.
* **SPU register hazards**: an instruction whose destination is also a source (`bisl $0,$0`) must read its
  operands first. The interpreter got this wrong for `bisl` (M0.20); suspect it whenever a job "returns" from an
  API call that never ran (no PM-side trace, result = whatever was in `r3` before).
* **Frame count**: `GCM_FLIPCOUNT=1` logs every flip with a timestamp.
* **Flips taken outside the command stream**: `_cellGcmSetFlipCommand` queues the flip into the title's command
  context only when at least `GCM_FLIP_SLACK` bytes are left before the context's `end` (default 0x1000, the margin
  the ring-recycling code keeps). Otherwise the flip is taken at call time, before the walker has executed the rest
  of that frame, and the frame can show without its last draws (here: the HUD). A title that steps fixed-size
  blocks through its own ring gets that on about margin / block size of its flips. `GCM_FLIP_DIRECT_LOG=1` prints
  the refusals (`[flip-direct] n: ctx .. begin .. end .. current .. (N bytes left), M queued so far`; the first 40,
  then every hundredth). `GCM_FLIP_SLACK=0` writes the marker whenever 8 bytes are left. The runtime's default is
  unchanged; this port's play scripts set 0 (measured in STATUS: no incomplete frame in 245 dumped fight frames
  against 6 of 121, no speed cost seen). Since 2026-11-22 the port's `main.cpp` sets 0 itself when the variable
  is unset (an exe built before that still needs it passed; the stuck arena shot was no more frequent with it: 8
  of 33 fight-save runs against 16 of 58 with the runtime's margin).
* **Frozen frame clock / walker** (port): `GOW_CLOCK_WATCH=<s>` names the frame-clock step that made no progress for
  s seconds. While draining, it adds `[clock-watch] rsx_phase=` (1 clear, 2..5 BEGIN flush, 0x100+n
  `bind_texture(n)`, 6/7 draws) and `vk_fence_waiting` (GPU wait or CPU work). When flips stop, it prints a
  `[walk]` report: get/put/ref/ref queue, the last 16 decoded FIFO words, the words at get, and what the ring holds now
  after the last decoded word. `GCM_SEMALOG=1` logs every new ACQUIRE blocking point without the rest of
  `GCM_RECDBG` (which slows the walker enough to hide timing stalls).
* **FIFO park/kick protocol**: `GCM_PARKLOG=1` logs each self-JUMP park the walker reaches and when it is released,
  `[kick]` for every PPU store of "JUMP to the next word" (the title's park release), `[park-patch]` for SPU PUTs
  over the current park, and `[park-reset]` if an SPU PUT writes a self-JUMP back over a released park. The `[walk]`
  report then lists recent kicks and the `GET_REPORT`s within ±0x14000 of get (offset range
  `GCM_WALK_REPORT=<lo>-<hi>`, default 0x1E000-0x20000, the RsxSync report slots).
  The runtime hooks behind it (`g_spu_put_observer`, `g_ppu_jump_store_observer`) are NULL unless a library installs them.
* **Walker history and unfilled holes** (`[walk]` report, needs `GCM_PARKLOG=1`): `spu-put` lists the SPU PUTs into the
  FIFO ring near get (ring range `GCM_PUTRING=<lo>-<hi>`, IO, default 0x280000-0xA80000; wid 13 RenderJobs writes 0x4000
  chunks with self-JUMP holes, wid 15-17 EDGE fill them); `ref to park` scans `GCM_WALK_SCAN=<lo>-<hi>` (EA, default
  0x21600000-0x21C00000) for the parked word's EA/IO and the words pointing at it (EDGE job descriptor and job-list
  entry); `jump` and `report-done` are the last JUMPs taken and main-memory GET_REPORTs executed; `armed report` lists
  RsxSync report slots (`GCM_WALK_ARMED`, default 0x2001ED00-0x2001EE20) whose `+0xC` halfword is still set, plus every
  GET_REPORT for them in the ring (old laps stay in memory: check the `jump` path before calling one "executed");
  `GCM_WALK_DUMP=<ea>[@<off>...],<bytes>[;...]` dumps raw memory; each `@off` dereferences (`a = *(a + off)`), so
  `967438@0@24,10` dumps the third dependency counter of the PPU job record `*(0x967438)`.
* **Frame timeline knobs**: `GCM_REPLOG=1` logs every main-memory GET_REPORT the walker executes (`[report] io arg t`);
  `SPU_DMA_EA=<lo>-<hi>,<lo2>-<hi2>` takes a second range and `SPU_DMA_EA_MAX=<n>` (decimal) lifts the 300000-line cap;
  `GCM_WALK_FIND=<vlo>-<vhi>[@<ealo>-<eahi>]` lists words with values in a range at the `[walk]` report; the report
  also prints the newest frame header (`frame +0x200..+0x810`) and the current words at the last jump sources.
  Combining `SPU_DMA_EA` (EDGE lists + FIFO), `SPU_ATOM_EA=99AA80` and `GOW_MLAA_LOG=1` gives the per-frame order
  X → W → R1 → Y → EDGE fills → R2 (see FEASIBILITY M0.24).
* **Who writes what into the FIFO / a job list**: `PPU_WVAL=<value> PPU_WVAL_LO/HI` (exact word, guest stack on the
  first 3); `PPU_WJUMPBACK=<ea-io delta>[,<min>-<max>]` logs PPU stores of a JUMP that points `min..max` bytes behind
  itself (a buffer wrapping to its begin); `SPU_DMA_EA_FIND=<vlo>-<vhi>` lists payload words in a value range in each
  `[ea-dma]` line and `SPU_DMA_EA_PEEK=<ea>` appends the current guest word at ea. GoW:A frame segments: record table
  `*(0x81B9F8)` (16-byte `{key, value}`, count `0x967E60`), sorted then linked by `0x369184`; trace `0x36971C` with
  `PPU_TRACE_DUMP=36971c,0x967E68,0x240,1` to see each frame's segment list.
* **Who moves a write pointer back**: `PPU_WDEC=<ea>` logs every 4-byte PPU store to ea that lowers it (small steps
  with a guest stack) and any other-width store covering it. `stvx` is lifted as a raw memcpy and inline lifted stores
  can bypass the watch: then `GOW_GUARD=<ea> GOW_GUARD_RIP=auto` (page guard; guest stack on the first write from each
  distinct lifted-code instruction) names the writer. `PPU_DELAY_FN=<fn>,<ms>` sleeps on every entry to a guest
  function (timing experiments; needs the `PPU_TRACE_FUNCS=all` lift).
* **Who overwrites a word, from any source**: `GOW_GUARD=<ea> GOW_GUARD_QUIET=1 GOW_GUARD_MAX=<hex>` reports the
  write that takes the word past `<hex>` with the faulting rva, host thread and host stack (`[GUARD] OVER-MAX`, then
  `host#n rva=`), however it was written (lifted code, a runtime memcpy, an HLE, the RSX walker). QUIET keeps one line
  per distinct writer of the watched 32-byte line. Resolve the rvas with the link map
  (`build_v015/MyGameRecomp.map`, image base 0x140000000); llvm-symbolizer finds nothing (no debug info). This is
  how `nv3089_blit` was caught writing the frame counter (M0.45).
* **RSX writes into main memory**: an NV3089 blit whose VRAM rectangle leaves VRAM is skipped and logged
  (`[nv3089] blit leaves VRAM`); `GCM_BLIT_OOB=1` performs it as before (it wraps into main memory).
  `GCM_SETTLE_MS=<ms>` (default 2, 0 = off): how long the FIFO walker re-reads a JUMP/CALL word to unmapped IO
  before resyncing, for a park released while its segment is still being written.
* **The title's own error message as a breakpoint**: `TTY_BT="a|b"` (alternatives separated by `|`) dumps the
  registers, host chain and guest stack of the thread that printed a matching line (first 6 hits).
  `TTY_BT_DUMP=<ea>:<len>[,...]` adds guest memory to the first hit; `@<ea>:<n>:<len>` treats ea as n pointers and
  dumps len bytes at each. GoW:A's `invalid size` comes from its CopyLocalMemory `0x374A80` (rejects sizes
  >= 0x20000000), fed by the VRAM-defrag copy queue drained by `0x373690`: count `0x96E710`, 12-byte entries
  `{dst, src, size}` at `0x96E714`, pushed on the main thread (by `0x372B70`/`0x3717B4` from the pending-move list
  `0x96E58C`, count `0x96E70C`). In the corrupted runs only the size word is garbage.
* **Every non-title writer of a page**: `GOW_GUARD=<ea> GOW_GUARD_QUIET=1 GOW_GUARD_PAGE=1` prints one
  `[GUARD] PAGE-WRITER` line (host chain) per distinct writer of the whole page that is not lifted PPU code -- the
  runtime, an HLE, the RSX walker, an SPU DMA. The title's own stores are not reported.
* **Record arrays**: `GOW_GUARD_LEN=<hex bytes>` extends the guard from `GOW_GUARD` over several pages, and
  `GOW_GUARD_NEG=<stride>,<off>` reports the write that makes the 32-bit field at `<off>` of a record negative
  (`[GUARD] NEGATIVE`, with host stack, guest registers and guest stack). `PPU_DESC_CHECK=<fn>,<table>,<count>,<limit>`
  walks a pointer table of block descriptors `{+8 offset, +0xC size}` on every entry to fn and reports any that
  ends past limit (`[DESC] bad`). GoW:A: `GOW_GUARD=2154B4C0 GOW_GUARD_LEN=23400 GOW_GUARD_NEG=80,C`,
  `PPU_DESC_CHECK=373690,96B51C,96DDBC,0C034B80`. The release that writes the size is `0x370E48` (object in r4:
  `+0x1C` size, `+0x44` descriptor). `GCM_LOCAL_SIZE=<hex>` overrides the reported local size.
* **VRAM-cache release guard** (`port/gow_vram_guard.c`, inserted by `scripts/patch_lift.py`): skips a release of
  `0x370E48` whose descriptor has nothing resident (`desc+0x20 == 0`), marks its side entry not resident and drops it
  from the LRU; logs `[vram-guard]`. On by default, `GOW_RELEASE_GUARD=0` turns it off (a mitigation, see STATUS M0.46d).
  `GOW_RELEASE_GUARD=3[,<frames>]` (experiment, not the default) also refuses the release of a texture that 0x3A7B3C
  marked wanted within the last `<frames>` frames (default 8), leaving its entry untouched; logs `[vram-guard-want]`.
* **What the title's texture pool is doing** (same file; hooks and label hooks in `scripts/patch_lift.py`):
  `GOW_RELEASE_STATS=<s>` prints every `<s>` seconds `[vram-release] N s: R releases, X MB of top mips, V refused
  by the guard | pool A + B of total = ratio | probes ... | pending ...` (the compactor at 0x372B70 releases
  while the ratio is over 0.75; the probes count entries of five guest functions, the last three belong to the
  level loader and stay flat during play) and `[vram-census]`, the number of side entries carrying each flag.
  It also follows one texture, the first object released six times once 100 s have passed since the first
  release: `[vram-spec] frame F at <poll point>: ... side flags X (was Y) ...` on every change of its side flags,
  descriptor, size or resident bytes, and `[vram-want] frame F site S tid T: want W value V threshold T | ...`
  for each look 0x3A7B3C takes at it (the value it compares, the threshold, the flags and stamp before, the
  stored metric). `[vram-loaded]` logs the entries of 0x370B48 (r3, r4 and the word at 0x0096DF44 it works on).
  `GOW_WANT_MARK=<metric>` marks a frame whose first look at that texture has a metric below the given one, for
  the runtime's `PPU_FRAME_FUNCS` (below).
* **Following a pointer field in a trace**: `PPU_TRACE_DUMP=<fn>,<reg>+<off>,<len>,<hops>` starts at
  `gpr[reg]+off` before the hops, e.g. `370E48,4+0x44,30,1` dumps the descriptor the released object points at.
* **Two runs at once**: `INST=b` in `work/ab_exe.sh` gives the run its own `/dev_hdd1` (`vfs/cache_b`) and save
  root (`gamedata_b`); copy the build to `work/port/build_runA` / `build_runB` and run with `EXEDIR=runA|runB`
  so a rebuild never touches a running exe.
  A `REFRESH` file in a run dir naming a build dir (e.g. `build_v017`) makes the next `ab_exe.sh` run copy that
  exe and map in first. Never edit `ab_exe.sh` while runs use it: `sh` reads the script as it goes, and a
  changed file makes the running copy execute garbage (it truncated two logs once). Two game instances use
  ~2 GB each; a full PPU rebuild beside them needs `ninja -j6` (`NINJA_JOBS`), not the default -j14.
* **SPU PUT ordering** (`SPU_PUT_HEAD_LAST`, port default 1 since M0.49): the first 16 bytes of every SPU PUT are
  stored last, behind a store fence. An EDGE job releases an RSX FIFO park with the PUT that carries the segment;
  a front-to-back copy let the walker follow the release into unwritten words (`[cellGcmSys] FIFO JUMP to unmapped
  IO ... drain stops here`), and the EDGE job waiting for ring space (pc 0xC834, r5 = RSX label 0x70000C80) froze
  the game. `0` restores the plain copy.
* **Stuck policy-module runs**: `[pm-hang]` lines (every 2 s past the threshold) now name the loaded image, task and
  overlay and dump r0-r15 once per stuck run. `SPURS_POLL_SELECT=1` answers selectWorkload polls with a selection
  (own wid while productive); it deadlocks GoW:A on the 2-thread kernel, so it is only for scheduler experiments.
  `[vram-guard-underflow]` counts releases the VRAM guard refused because the block size would go negative.
  The VRAM descriptor table sits at 0x2154B4C0 or 0x8154B4C0 depending on the run: `TTY_BT_DUMP`'s `@` pointer
  form skips targets at or above 0x40000000, so dump 0x8154B4C0 in explicit `<ea>:2000` chunks. `[pm-hang]` also
  prints the run's poll count, last answer, live readyCount/contention and a loop-pc histogram (2000 samples).
* **Level frame rate**: `python repo/analysis/level_rate.py run.log...` prints three numbers:
  - `window`: game frames per second over 540 s, starting 60 s after the level load burst.
  - `play`: from the end of the loading screen to the end of the run.
  - `tail`: 600-1080 s.
  The loading screen counts ~17 game frames/s and can outlast the 60 s, so `window` sometimes reads high. Use
  `tail` (or `play`) to compare A/B pairs. Level entry time varies by run (120-330 s on the fast route).
* **SPU float**: the port builds with `SPU_FP_NATIVE` (CMake `GOW_SPU_FP_NATIVE`, default on): single-precision
  SPU ops run as native instructions under round-toward-zero. `SPU_FP_CHECK=1` compares every one with the exact
  path and prints `[spu-fp]` mismatches and a running count. The same option sets flush-to-zero and
  denormals-are-zero in the SPU thread's MXCSR (`SPU_FP_DAZ`, exact because SPU singles have no
  denormals). Rebuild with `-DGOW_SPU_FP_NATIVE=OFF` to rule it out.
* **Async Vulkan submission**: `VK_ASYNC=1` (port default) keeps up to 3 batches in flight (`VK_ASYNC=0` waits at
  every flush, the thing to try for a rendering bug that might be ordering).
* **SPURS scheduling knobs**: `SPURS_PM_RERUN_US` (port default 2000; the second argument of `work/ab_exe.sh`
  overrides it), `SPURS_KERN_SPUS` (port default `0,1,2,3,4,5`), `SPURS_EDGE_DIAG=<s>` with `SPURS_EDGE_WIDS`
  (whether those workloads ever run side by side), `SPURS_MAXCONT="<wid>=<n>,..."` (run that workload on n virtual SPUs whatever its registered
  maxContention, lanes 1..n-1 on threads created per dispatch; slower than `SPURS_LANES`, not set by default),
  `SPURS_LANES="<wid>[,<wid>...]=<n>[;...]"` (up to n kernel threads run that workload's module at once, each as
  the SPU it plays, only on SPUs the workload has a priority on; the port's default is
  `SPURS_LANES=15,16,17=3;3,7=3;9,10,11,12=3`, the EDGE lists, General6 and BatchJobList, and the four RenJobSet lists;
  `SPURS_LANES=off` disables it),
  `SPURS_RERUN_YIELD=1` (end a rerun window when a workload this SPU ranks higher is ready; logs `[spurs-ry]`
  counts every 60 s; default off, measured neutral on GoW:A),
  `SPURS_PM_RERUN_WIDS="<wid>[,<wid>...]=<us>[;...]"` (a rerun window of their own for those workloads; default
  unset, measured neutral on GoW:A). `PS3_SAMPLE_WIDS=<w>[,<w>...]` keeps only the host samples of kernel
  threads running those workloads (with `PS3_SAMPLE=2 PS3_SAMPLE_HOST=1`).
* **Timer resolution**: the port opts out of Windows 11 power throttling so its 1 ms timer resolution holds without a
  visible window (`GOW_TIMER_FIX=0` skips that). PS3_FTRACE shows the SPURS kernel threads' between-pass pauses as
  SPU_WAIT spans with `a=0x51EE` and resident-slot waits with `a=0x5107`. `GOW_CLOCK_WATCH=<s>` names the walker's
  state when flips stop.
* **Decrementer clock**: `SPU_HOST_NS=qpc` reads the SPU decrementer's host clock from QPC instead of the
  calibrated TSC (A/B switch; measured drift 0.75 ppm).
* **Faster runs**: `work/ab_exe.sh` reads the pad script from `NAV_PAD` (default `work/nav_pad_fast.txt`: CROSS
  from 40 s skips the intro movie, then Continue Game) -- the level is reached at ~160 s instead of ~420 s.
  `work/nav_pad_slow.txt` is the old schedule. `PPU_TRACE_ADDRS`/`PPU_TRACE_MAX` pass through to the run.
* **HLE that writes into the title's command context**: `_cellGcmSetFlipCommand(ctx, id)` writes a flip marker at
  `ctx->current`; its ring-wrap shortcut only applies to SDK-style contexts. Suspect HLE first when a title's
  `current` jumps without a store from title code.
* **WWS job-list state**: workload data `+0x08` = current row/list, rows at `+0x40+0x10*n` = {u16 high-water, u16 next
  index, u16 lanes...}; list at `+0x3C` (EDGE) or the four list pointers at `+0x30` (RsxSync). Entries `{u32 cmd, u32 arg}`:
  1 job, 3 nop, 4 end/next list, 2 and 5 are both gated at allocation on the halfword at `arg` being 0 (the PM reads the
  counter `(count<<16)|(wid<<8)|flags`). `SPURS_PM_HANG_LS=<ls>,<bytes>[;...]` adds LS dumps to `[pm-hang]`;
  `SPURS_PM_ENDLS_WID=<lo>-<hi>` prints them (`[pm-end]`) at the end of the next three runs of those wids once the
  `[walk]` report has fired. The WWS PM caches the list line at LS 0xD00 (EA at 0x1500).
* **Is a HUD part missing because a frame was cut short?** Not if it is missing for a stretch. The title takes
  the health cluster and the right-edge meter off the screen for seconds at a time when the player does nothing
  (a frame every ten presents shows unbroken stretches with sharp ends; in the bench it happened whenever the
  button script starved on a loaded host: count the `[cellPad] PAD_FILE press` lines of a run, about 300 in 600 s
  is the intended rate). A frame presented before its tail shows as scattered
  single frames, loses the prompt text or the flame too, and comes with refused flips (`GCM_FLIP_DIRECT_LOG=1`).
  Dump densely (`PS3RECOMP_VK_DUMP_EVERY=10`) before reading a missing bar as a bug.
* **Where is every thread at a given second?** (port) `GOW_STACKS_AT=<s>[,<s>...]` prints the guest stack of
  every PPU thread (tids 1-47, tag `at<s>`) at those seconds since start. Two times a second apart tell a blocked
  thread (same sp and lr) from a running one. For a state only some runs reach, the same dump from a run that
  got there and one that did not shows whether any thread waits in a different place (for the arena shot that
  does not play: none does).
* **Which guest functions did a run enter in a time window?** (needs the `all` lift) `PPU_COV=<from s>:<to
  s>:<path>` records every guest function entered between those seconds (counted from the first traced entry,
  i.e. the guest's start: 1.3-3.2 s ahead of the `[flip]` clock in GoW:A; the `[ppu-cov] window open at ... ms`
  and `window closed` lines in the log place it). When the window closes it writes one line per function:
  address, entries, entries on thread 1, a mask of thread ids (bit 31 = id 31 and above), first and last entry in
  ms from the window's start. Nothing is written if the run ends first. `python analysis/covdiff.py --a <dumps>
  --b <dumps> [--main] [--top N]` prints the functions entered in every A run and in no B run, and the reverse,
  ordered by first entry: for a state only some runs reach, A = the runs that got there, B = the ones that did
  not. The hook stays live for the whole run (a few percent of the main thread), which shifts thread timing: count
  the outcomes of such runs separately. Give every run the same window, and one long enough to cover what the
  other group may only do later (a diff of windows that end at different points of the scene mostly lists that).
  `PPU_TRACE_ADDRS=<addr,...>` with `PPU_TRACE_MAX` may be set in the same run: its `[FN ...]` lines give each
  entry's `lr`, the caller that the lifted source does not show for functions reached through a table.
  `PPU_TRACE_CHAIN=<n>` adds, after the first n `[FN]` lines of each traced function (up to 64 functions), a
  `[FN <addr>]   chain:` line with the return addresses the callers saved, innermost first: the whole call
  path, where `lr` alone stops one level up.
* **Does a behaviour follow the title's time step?** (test instruments, default off) `PS3_CLOCK_SCALE=<pct>,<from
  s>` makes the guest-visible clocks (the timebase, `sys_time_get_system_time`, `sys_time_get_current_time`)
  advance at pct percent of host time from that second after the first guest clock read, with no jump at the
  switch (`[clock] PS3_CLOCK_SCALE: switch at ... s` in the log). Sleeps, timeouts and the vblank stay on host
  time, so it is not a way to play: it holds the host's slowness fixed and changes only the step the title
  computes from its clock. (port) `GOW_VBLANK_MS=<ms>[,<from s>]` changes the vblank period the same way (the
  default is 16; with a from-time the menus and the load keep 60 Hz). Check the manipulation in every such run:
  something the title times (a scripted sequence's events, traced with `PPU_TRACE_ADDRS` on a `PS3_FTRACE`
  timeline) must stretch by the factor set; if it does not move, that clock is not the one the title steps on
  and the run says nothing.
  `PS3_CLOCK_STEP_CAP=<ms>[,<from s>]` (opt-in, default off) is the same idea as an option rather than a test:
  the guest clocks advance at most <ms> from one flip request to the next. Past the cap they creep at 2% of host
  time (strictly increasing for every thread) up to 250 ms into the frame, then run at host rate (a load or a
  hitch is not a slow frame), and they carry on from there at the next flip. A title that takes its step from
  its clock then sees no step above the cap from a frame shorter than 250 ms: under 1000/<ms> frames a second
  the game slows down instead of taking larger steps. Sleeps, timeouts, the vblank and the audio stay on host
  time. `[clock] PS3_CLOCK_STEP_CAP:` lines mark arming and activation.
  First version (f29686d4): Verified on GoW:A, 2026-11-23 (STATUS has the counts): on the fight save, under the slow-down that sticks the
  arena every time, `58,140` passed 4 runs of 4 and `58` from the start 2 of 2 (the uncapped control on the same
  build stuck); unslowed, `58,140` passed 8 of 8; a 700 s New Game replay with `58` from the start ran through
  with the cap rarely active. Not verified: sound, the cap from the start unslowed through that arena, slow
  stretches other than that fight, long play, other titles.
  The first version read the host clock twice, once for the clock and once for the lag: a reader delayed
  between its reading and the lock could get a lower clock than before, and the separate roundings could fall
  by one unit. 465eec14 takes every host reading under the cap's lock and initializes `PS3_CLOCK_SCALE` on
  every clock path again (with both unset each clock is the pre-cap code); e05424bd converts the now-minus-lag
  difference once, after the old code fell 26,291 / 384 times in a 200,000-read creep sweep. The unit test
  `tests/test_clock_step_cap.c` covers the lock-held probe, the scale regression and a monotonic sweep.
  Verified on GoW:A, 2026-12-08, on the exe built from e05424bd (STATUS has the counts): on the fight save,
  under the slow-down that sticks the arena every time, `58` passed 4 runs of 4 and the slowed uncapped control
  stuck; unslowed, `58` passed 4 of 4 (cfU_1-2, ccA_1-2) while the unslowed uncapped run stuck in 1 of 2
  (ccB_2); in the unslowed ABBA the fight fps read 11.4 / 12.4 with the cap against 11.2 for the one uncapped
  run that reached the fight (ccB_2 stuck before it), inside the window-to-window spread, so no cost and no
  gain is established there; a New Game replay with `58` from boot ran to 698.7 s
  without a crash or hang and with the same 31 map/unmap sequence as the earlier replays. Not verified: sound,
  long play, other scenes, other titles. The cap stays off by default; `PLAY_CAP=58` in the private play script
  opts in.
  Reading its cost from a `PS3_FTRACE` timeline: with d the flip-to-flip times, the guest clock advances
  g = min(d, cap + 2% of the rest) for a frame under 250 ms. The sum of g over the sum of d is the guest clock's
  rate against host time. For a title that limits its own step to L, the game-speed cost against the same run
  without the cap is the sum of min(g, L) over the sum of min(d, L); it cannot fall under cap/L.
* **Reproducing the arena state that does not play** (port; STATUS has the counts). On the fight save with the
  stick held forward from 150 s (`STICK=128,0,128,128,150,175` in the run scripts) slow the EDGE lists while
  Kratos walks in: `SPU_SLOW_PCT=300 SPU_SLOW_WIDS=15,16,17` from the start (every run so far), or only during the
  walk with the in-run lever, `GOW_AB="slow,20,150" GOW_AB_PERIODIC=1 GOW_AB_SLOW=300` (3 of 3; the state stays
  when the speed returns). Slowed only before the walk (`"slow,10,140"`) or only after 170 s it does not stick.
  `PS3_FTRACE` and `PPU_COV` do not hide it under that slow-down (3 of 3 each); at full speed a tracer changes
  the rate (the timeline tracer or a sampler on: 0 stuck of 20; the function hook live, as with `PPU_COV` or
  `PPU_TRACE_ADDRS`: 6 of 9). Reading a run: `GOW_AB="none,1,140"` prints one `[ab]` line a second from 140 s with the draws; the
  transition's log markers are six `[cellGcmSys] UnmapIoAddress` lines (the first with `io=0x07100000`) and then
  `MapMainMemory(ea=0x88200000, ...)` and `MapMainMemory(ea=0x88A00000, ...)`. About 4-5 s into the walk the draws
  fall from about 2,400 to about 1,900 a frame; a good run shows the arena in the next second (2,800-3,350 draws
  at 8-10 fps for 4-5 s), the unmap lines about 2 s later, the second map line about 3 s after those, then 250-360
  draws for about 23 s (the cinematic) and the fight; a stuck run goes 1,900 -> 1,300-1,600 -> about 780, the
  unmap lines a second later and the map lines within 2 s, then 690-770 draws for good. A bench figure for the
  fight is only taken from a run whose draws show the fight.
* **Where is the main thread when flips stop?** `GOW_CLOCK_WATCH=<s>` prints three `[GSTACK:stall-main]` guest stacks
  (`ppu_dump_thread_stack(1, ...)`); identical sp/lr = blocked. This beat a day of reasoning about pipeline cycles.
* **SPURS tasksets**: `SPU_TS_COMMITLOG=<taskset ea>` logs the bitsets at each SPU commit to that taskset's header line
  and the candidates of the start scan (`[taskset-kick]`). `[taskset] ... not dispatched twice` marks a duplicate
  dispatch that was suppressed. A task ELF field with low bits set (e.g. `0x00681884`) was written by SPU-side
  `cellSpursCreateTask` (flags; the ELF is at `& ~0xF`).
* **SPU atomics on one line**: `SPU_ATOM_EA=<ea>[,<ea>...] SPU_ATOM_EA_MAX=0 SPU_ATOM_FULL=1` (up to 4 lines;
  `SPU_ATOM_FULL=2` prints the whole line, `SPU_ATOM_PUTONLY=1` skips GETLLAR polls). PUTLLC lines carry RAM and
  STORE, so a diff shows which word each job changed (used to prove a decrement was never issued rather than lost).
  WWS list row `+0x70` = `{u16 next index, u16 index}` plus one in-flight job slot per SPU lane (`FFFF` = idle),
  written only by the policy module (GoW:A PM: `pc 0x2540` allocates, `pc 0x35E0` completes).
* **Port defaults that hide GoW:A-specific walker traps**: `GCM_FIFO_CIRCLE_PASSES=0` (no "circling" resync to the
  fixed `put`), `VK_TEX_OFF=1` (no CPU texture decode until guest shaders exist). Override them on the command line.
* **`lr` in `[wwsjob]` lines** is `r0` at the moment of entry, not a link: a job resumed by `bi` after an API
  call shows whatever it had loaded into `r0` (e.g. the API table word).
* **MLAA HLE log**: `GOW_MLAA_LOG=1` logs every task share (label, counter before/after), not only the first 60.
* **MLAA**: `GOW_MLAA=lifted` runs the real MLAA tasks (image 14) instead of the HLE in `port/gow_mlaa_hle.c`.
* **SPURS tasks**: `SPURS_TASK2_STUB=1` restores the old accept-only `cellSpursCreateTask2`. SPU `BRANCH-TO-0` lines now
  print `ls[pc-4]`/`ls[pc]`/`r3`: a `stopd` (`0x280xxxxx`) or `stop` word there is a job assert, not a missing lift.
* **PSARC helpers**: `analysis/psarc_find.py <regex> <psarc...>` lists entries; `analysis/psarc_extract.py <psarc> <name> <out>`
  extracts one (use `MSYS_NO_PATHCONV=1` in Git Bash so `/DIR/NAME` is not rewritten).
* **Name hash**: Jenkins one-at-a-time over the upper-cased string, seed 0, no final mix (`0x3C4380`); DC symbol tables are
  sorted (hash, offset) pairs at the end of each `.dcb`.
* **Oracle**: RPCS3 boots the game and is good for behavioural comparison. It uses LLE for most firmware libraries,
  so it does not trace HLE calls.

**Native job driver** (`spurs_wws_native.c`, off in the toolkit, the port's default is `SPURS_WWS_NATIVE=2,3,7,9,10,11,12,13,15,16,17`): `SPURS_WWS_NATIVE=<wid>[,<wid>]` picks the workloads, `off` goes back to the lifted module; `g_spurs_wws_native` is read at each run, so `GOW_AB=wws,...` flips it inside a run. With `SPURS_PM_PROF` it prints `[wws-native] w<wid>: runs= native= (<share>)`, the fallback reasons, and us per job for claim, stage, load, job and tail. `SPURS_WWS_CHECK=1`: every other run the lifted code makes the claim and it is compared with the C prediction, each run compares the staged record, and the end of a run checks the ledger; a mismatch prints `CHECK FAILED` and turns the path off, so native coverage reads lower in that mode. `[pm-jobt]` needs a lab build. `SPURS_WWS_LOAD`: 2 C load plus code reuse (default), 1 C load, 0 lifted; `GOW_AB=wwsload,...` flips it. The line adds bytes and transfers per job, `reuse=`, `loadchecked=`, and refusals as `load:slot`, `load:op`, `load:set`, `load:use`, `load:pages`, `load:tag`. A `load: buffer` failure at LS 0x11000 or above may be guest data moving between the two GETs: triage it first.

## RAG index (local, optional)

The project is indexed in a local RAG server (collections `gow-recomp` for this repo and `ps3recomp` for the SDK).
`scripts/rag-manifest.json` declares what is ingested; `scripts/rag_hook.py` is a Claude Code `PostToolUse` hook
(registered in the parent folder's `.claude/settings.json`) that stages patches/JSON as `.txt` and asks the assistant to
re-ingest after each `git commit`/`git push`. Never add game data, firmware or lifted output to the manifest.

## Lock-line call sites (inventory, 2026-11-05)

Built 2026-11-05 (toolkit f24e9049, `PS3_LOCKLINE_STRIPES=1`, GoW:A port default; 0 = the global lock). The inventory
that briefed it: Brief for a striped lock-line rewrite (STATUS, "Striped lock-line design"). Sites of `spu_lockline_lock` outside the
tests, toolkit paths:

- Single line, EA known at the call (26): `spu_mfc_atomic` GETLLAR slow path (`spu_channels.c`, only when
  `spu_coh_reserve_fast` fails), PUTLLC, PUTLLUC/PUTQLLUC; `mfc_do_transfer` PUT re-check after an unlocked copy
  (`spu_dma.h`); `spu_taskset2_set_exit`, `spu_signalled_update` (`spu_workload.c`); `VM_WRITE_COH` (both
  `ppu_memory.h` and `ppu_loader.cpp`), `ppu_stwcx`, `ppu_stdcx`, `ppu_stwcx32`, `ppu_stdcx64` (the last two inside
  `resv_lock(L)`); cellSync `sync_cas`, `cellSyncMutexInitialize`, `sq_apply`, `sq_and`; taskset
  `spurs_taskset_bitset_update`, `spurs_taskset_take_slot`; cellSpurs `spurs_ef_set_locked`,
  `cellSpursAddWorkload`, `cellSpursReadyCountStore`, `spurs_ready_exchange`, `cellSpursEventFlagWait`,
  `TryWait`, `Clear` (all released through `ef_line_end`).
- Range (7): `mfc_do_transfer` SDCRZ (up to 16 KB) and PUT over reserved lines, `vm_memcpy_to`, `vm_memset`,
  `gcm_row_copy` (`cellGcmSys.c`), `spu_taskset_task_exited` (writes one line, reads task info and ELF headers).
- No guest memory (3): `SPU_WrEventAck` (`SPU_EVACK_LOCK`, on by default; M1.03 showed dropping it costs tails),
  `spu_coh_unregister`, `spu_coh_forget_range`.
- Every "notify" (`spu_coh_notify_write`) walks all of `s_coh_ctxs`, clears holders' `resv_valid`, sets their
  event and wakes them (`spu_ch_wake`, their SRW lock), and calls `ppu_resv_break_line` (walks `g_resv_ctxs`).
- Notes: (a) `VM_WRITE_COH` notifies only the line of `addr`; an unaligned 4/8-byte write that spills into the
  next line is not notified. (b) Lock order is `resv_lock(L)` then the lock line; it is not recursive, which is
  why HLE sites use raw byte accesses while holding it. (c) `spu_coh_reserve` does a plain read-modify-write of a
  `s_coh_bitmap` byte that covers 8 lines (1 KB): stripes must share that byte (key `ea >> 10`) or the update must
  be atomic. (d) `s_coh_ctxs` holds every context that has ever reserved (`coh_listed`), not current holders; the
  unlocked GETLLAR fast path relies on it, moving `resv_ea` to any marked line while listed.
