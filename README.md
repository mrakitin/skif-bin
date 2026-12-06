# skif-bin

A personal collection of utility scripts written during Max Rakitin's
[Ph.D. research](https://old.susu.ru/sites/default/files/dissertation/rakitin_maksim_sergeevich.pdf) in
computational materials science (2008–2013) at
[South Ural State University](https://www.susu.ru/en),
used on the university's
[SKIF-Ural](https://www.top500.org/system/175584/),
[SKIF-Aurora](https://www.top500.org/system/177384/) and
[Tornado SUSU](https://supercomputer.susu.ru/en/us/tornado_susu/)
supercomputers. The scripts mainly support
[WIEN2k](http://www.wien2k.at/) DFT calculations of iron alloys with hydrogen.

This repository is an archive: everything was committed as a single snapshot
in 2017. It isn't maintained, and most scripts assume the original cluster's
setup.

Languages: mostly Bash, plus some csh, Python 2 and C++.

## Contents

### Cluster job management (`q*` scripts)

Wrappers around the PBS (`qstat`) and SLURM (`squeue`) job schedulers.

- **Status and monitoring:** `qmystat`, `qtop*`, `qmon`, `qcheck`, `qusers`,
  `qfree`, `qmachines`, `qnode`
- **Running jobs:** `qrun` (WIEN2k running jobs processor), `qrerun`, `qjob`,
  `qmysub`, `qskill`, `qzkill`, `qdel_tasks`
- **Cleanup and notifications:** `qzip`, `qrestore`, `qmail`, `qdone`
- **Node monitoring:** `mydaemon`, `qstat_list`, `mynodes*`, `meminfo`,
  `node_test`
- **Email notifications:** `qdone`, `qmon`, `qcheck`, `qday` and `qmail` send
  mail with the system `mail` command: job done, failed or interrupted, the
  scheduler going down or coming back up, daily summaries, and files sent on
  request. Addresses are read from `$HOME/bin/skif-bin/.config/MAILBOX.$USER`,
  which isn't part of this repository.

### WIEN2k pre- and post-processing

- **Structure conversion:** `struct2rsm*` (WIEN2k `.struct` → `.rsm` for
  viewing), `python/struct2poscar.py` (→ VASP POSCAR), `struct2xls.py`,
  `xyz_struct.py`
- **Reading results:**
  - Energies: `find_energy*.sh` (Fermi and total energy from `.scf` files),
    `volopt_info*`
  - Forces: `max_force*`, `qforce`
  - Magnetism and geometry: `magn_moments`, `get_atoms_shift.sh`,
    `distance_from_H`
- **Density of states (DOS) and plots:** `dos_generate`, `dos_norm`,
  `dos_plot`, `DOS_analyze.sh`, `eplot_png`
- **Reports:** `html_gen` (HTML reports with toggle boxes), `make_report`,
  `python/scf2excel.py`, `mmFeNi.py` (writes results to Excel with xlwt)
- **Patched or third-party WIEN2k tools:** `wien2k08_init_lapw`,
  `configure_int` (by Morteza Jamal), `settol_problem_solver.sh`

### `python/`: building structures and analyzing them

- Scripts that make defect structures by removing atoms: `del_H.py`,
  `del_Fe53Me.py`, `del_atom_VASP.py`, `remove_H.py`
- Batch setup scripts: `calc_prepare.sh`, `calc_Fe*.sh`
- `outcar_forces.py`: reads forces from VASP `OUTCAR` files
- `eldens/`: integrates the electron density around a hydrogen atom in an
  Fe54 supercell, with sample input and output data

### `cpp/`

Not related to the research:

- `Liberty/`: C++ textbook exercises
- A few small utilities and `compile_icc.sh`, a helper for compiling with the
  Intel compiler

## Caveats

- **Hardcoded paths:** scripts assume the original cluster layout, such as
  `$HOME/myqueue` and `$HOME/bin/skif-bin/...`.
- **Python 2 only:** the Python scripts use `print` statements and `file()`,
  so they won't run on Python 3 as written.
- **No tests, build or docs:** documentation is limited to the help text
  inside some scripts.

## License

BSD 3-Clause License. See [LICENSE](LICENSE).

`configure_int` (by Morteza Jamal) and `wien2k08_init_lapw` (a modified
WIEN2k script) were not written by the repository author and keep their
original authors' terms; the BSD license does not apply to them.
