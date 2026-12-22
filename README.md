# STIX-MWA: finding solar flares in radio observations

Finds solar flares seen by the X-ray telescope **STIX** (Solar Orbiter) that were also observed by the **Murchison Widefield Array (MWA)** radio telescope, downloads the matching radio data and produces plots. The result is a cross-matched catalogue of X-ray flares and radio observations that other researchers can use to study the radio emission of flares.

## What it does

1. **Match** (`src/find_flares_in_mwa.py`): reads the STIX flare list and the MWA observation metadata (queried through the MWA TAP service), corrects the flare times for the light travel time between Solar Orbiter and Earth (optional), and keeps flares that overlap an MWA observation. For each flare it stores the overlap percentage and the MWA project and observation IDs. Output: two CSV files, with and without time correction, in `info/`.
2. **Download** (`src/get_mwa_data.py`): requests the matching MWA data from MWA ASVO, either for a list of observation IDs or for flares from the catalogue.
3. **Plot** (`src/plot.py`): shows the STIX X-ray light curve, the MWA light curve and the radio spectrogram for each flare, with e-Callisto spectrograms for comparison.

Helper modules are in `src/helper_functions/` (STIX, MWA, MWA ASVO, e-Callisto, spectrograms).

## Installation

```bash
git clone https://github.com/PredragMatavulj/STIX-MWA
cd STIX-MWA

conda create -n stix-mwa python=3.10
conda activate stix-mwa
conda install -c conda-forge python-casacore
pip install -r requirements.txt
```

Python 3.8 and 3.10 are supported (the CASA version used requires this). `environment.lock.yaml` is an exact export of the environment used for the paper (Linux, x86-64); use it to reproduce the original setup: `conda env create -f environment.lock.yaml`.

The MWA download client is not on PyPI:

```bash
git clone https://github.com/ICRAR/manta-ray-client.git
cd manta-ray-client && python setup.py install
```

## Configuration

Copy `.env.example` to `.env` and fill in your MWA ASVO API key and the folder for the downloaded data (`ROOT_PATH_TO_DATA`).

## Usage

Run from the `src/` folder:

```bash
cd src
python find_flares_in_mwa.py   # builds the flare catalogue (needs the STIX flare list in ../info/)
python get_mwa_data.py         # downloads MWA data (set the flare range inside main())
python plot.py                 # plots light curves and spectrograms
```

The STIX flare list is expected in `info/` (see the path in `find_flares_in_mwa.py`). It is not included in the repository.

## Notes

The download step works around a WebSocket validation error in a dependency (`change_websocket_abnf` in `get_mwa_data.py`). MWA data are large; check the free disk space before downloading many observations.

## License

MIT, see `LICENSE`.
