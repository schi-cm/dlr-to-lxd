# Plan: dlr-to-lxd, a converter from the DLR trajectory datasets to the levelX format

Written 2026-11-18 as the brief for a new agent; to be approved by the user before the implementation starts. Chat
with the user in German, everything in this repository (code, docs, commits) in English.

## 1. Goal

A Python package with a command line tool that converts the published DLR trajectory datasets into the file format of
the levelX datasets (highD, inD, rounD, exiD, uniD, published by fka / levelXdata), so that tools written for those
datasets (loaders, visualisers, scenario extractors) can read the DLR data.

Background (decision of the user, 2026-11-18): the DLR datasets stay on Zenodo in their own format (DLR UT v1.3.1
today; a version 2.0.0 in an optimised own format is being prepared by the separate project `open-data-exporter`).
The levelX format is offered as a conversion, not as the published format. There is no common standard format for
trajectory datasets; levelX is the most widespread one for drone and infrastructure data, mostly because tools read
it (it was not found that other publishers copy it).

## 2. Inputs

### 2.1 DLR Urban Traffic dataset (DLR UT) v1.3.1 (first target)

- Zenodo doi:10.5281/zenodo.20919480, licence CC BY-NC-SA 4.0 (attribution "DLR Urban Traffic dataset (DLR UT)
  v1.3.1, German Aerospace Center (DLR), Institute of Transportation Systems"). One day, 2023-09-24, UTC.
  A local copy: `C:\Users\Clemens\projects\smp\data\raw\dlr_ut\DLR-Urban-Traffic-dataset_v1-3-1` (with the
  documentation PDF next to it); read only, never modify.
- Folder structure: `raw_data/trajectories/trajectories_<yymmdd-HHMMSS>_<yymmdd-HHMMSS>.csv` (15 min each, 96 files),
  `raw_data/traffic_lights/traffic-lights_*.csv` (1 Hz: timestamp, id, state), `raw_data/weather`, `road_condition`,
  `air_quality`, `meta_data/traffic_volume`, `meta_data/openscenario`, `map/bs-inner-ring-road-ut.xodr` (OpenDRIVE;
  `geoReference` = UTM 32N with the local origin at UTM easting 604763, northing 5792795).
- Trajectory columns (20 Hz, documentation section 4.1): `timestamp` (ISO with +00:00), `id` (int; the raw tracker
  id, a microsecond time stamp), `center_easting`, `center_northing` (m, UTM 32N, box centre), `velocity_easting`,
  `velocity_northing`, `velocity_magnitude` (m/s), `acceleration_easting`, `acceleration_northing`,
  `acceleration_magnitude` (m/s^2; the magnitude has no sign), `yaw` (deg, 0 = east, counter-clockwise),
  `dimension_length`, `dimension_width`, `dimension_height` (m), `classifications_pedestrian`, `_bicycle`,
  `_motorbike`, `_car`, `_van`, `_truck` (probabilities), `interpolated` (bool).
- A track can cross the boundary of two 15-min files: its frames are split over both files with the same id.

### 2.2 Later inputs (design for them now, implement later)

- DLR Highway Traffic dataset (DLR HT): the same exporter, one extra column `acceleration_signed`; local copies under
  `C:\Users\Clemens\projects\smp\data\raw\dlr_ht*` (check before use).
- DLR UT 2.0.0 from `open-data-exporter` (optimised own format, columns not fixed yet): keep the reading behind an
  input adapter (one module per source format) so that a new format is a new adapter, not a change of the core.

## 3. Output: the levelX format

Per recording `XX` (two digits): `XX_tracks.csv`, `XX_tracksMeta.csv`, `XX_recordingMeta.csv`, optionally
`XX_background.png` (top view of the site; `orthoPxToMeter` in the recording meta gives its scale).

Column names as the inD format (read from the public documentation of the loader tactics2d,
https://tactics2d.readthedocs.io/en/latest/dataset_support/ind/; **verify every name, unit and convention against
an official levelXdata format description or the public loader `drone-dataset-tools` of ika RWTH Aachen before the
implementation, and write down the source of each**):

- `tracks`: recordingId, trackId, frame, trackLifetime, xCenter, yCenter, heading, width, length, xVelocity,
  yVelocity, xAcceleration, yAcceleration, lonVelocity, latVelocity, lonAcceleration, latAcceleration.
- `tracksMeta`: recordingId, trackId, initialFrame, finalFrame, numFrames, width, length, class.
- `recordingMeta`: recordingId, locationId, frameRate, speedLimit, weekday, startTime, duration, numTracks,
  numVehicles, numVRUs, latLocation, lonLocation, xUtmOrigin, yUtmOrigin, orthoPxToMeter.

Conventions to settle (verify against the sources, then ask the user where the sources leave a choice):

- Coordinates local in metres: xCenter = easting - xUtmOrigin. Proposal: the origin of the OpenDRIVE map
  (604763 / 5792795), so data and map align without a shift.
- heading in degrees; check the levelX convention (0 = x axis, counter-clockwise like DLR's yaw?).
- frame = round((t - t_start of the recording) / 0.05 s), frameRate 20 (levelX recordings have 25 Hz; the DLR data
  are not resampled).
- trackId ascending from 0 or 1 per recording (check), a mapping file to the DLR ids (`XX_idMapping.csv` or a column;
  a track crossing two recordings keeps one DLR id but gets a trackId per recording).
- lon / lat velocity and acceleration in the body frame of the heading; lonAcceleration with a sign (< 0 braking),
  computed from the acceleration vector and the heading. Check that this matches the levelX definition.
- width / length: levelX writes 0 for VRUs in inD (check); decide with the user whether to follow that or to keep the
  measured size.
- class: map the DLR class with the largest probability per track (mean over its frames) to the levelX class names
  (inD: car, truck_bus, pedestrian, bicycle; rounD / exiD know more, e.g. van, motorcycle, trailer); the mapping goes
  to the user for a decision (van, motorbike).
- speedLimit: from the OpenDRIVE map (speed of the lanes) or a configured value; weekday and startTime from the
  first timestamp (UTC, documented as such; levelX gives local time? check).
- Traffic lights and weather have no place in levelX: write them as extra files with a clear name and say so in the
  README (e.g. `XX_trafficLights.csv`).

## 4. Structure

- Python >= 3.12, uv, package `dlr_to_lxd`, CLI `dlr2lxd convert --source dlr-ut-1.3.1 <dataset_dir> <out_dir>
  [--from ... --to ...]`; numpy / pandas / pyarrow / pyproj; no dependency on smp or open-data-exporter (they are
  other projects of the user; this one reads only the published dataset files).
- Modules: `sources/` (one adapter per input format: reads files into a canonical table), `lxd/` (writes the three
  files), `convert.py` (recordings, frames, ids, body-frame values), `check.py` (validation of the output).
- Vectorised per track; the whole day (96 files, about 3 GB) must convert in minutes on a weak laptop.
- Configuration of site constants (origin, locationId, speed limit, class mapping) in a YAML file per source.

## 5. Checks (tests on a few minutes of data only: the computer is weak)

1. Round trip: positions back to UTM equal the DLR positions (to the rounding); every DLR frame appears exactly once.
2. Consistency: xVelocity / yVelocity against the differences of xCenter / yCenter; lon / lat values against the
   vectors and the heading; frame numbers continuous per track.
3. Meta: numFrames = finalFrame - initialFrame + 1, counts in recordingMeta match the tracks.
4. A levelX tool reads the output: load it with a public loader (tactics2d or drone-dataset-tools; installing a
   package is fine, downloading data from levelXdata is not needed and their data must not be put in this repo) and
   plot one recording over the OpenDRIVE map.
5. Unit tests with a small synthetic DLR file (written by the test itself).

## 6. Steps

1. Verify the levelX format (column names, units, conventions) from public sources; write `docs/format.md` with the
   sources; ask the user the open choices (class mapping, VRU size, recording length, ids, origin) with options.
2. Adapter DLR UT v1.3.1, canonical table, tests.
3. Writer of the three files, conversion of one 15-min file, checks 1-3.
4. Whole dataset, background image (optional: rendered from the OpenDRIVE map, `orthoPxToMeter`), traffic lights as
   an extra file, check 4.
5. README (how to convert, the licence of the input stays CC BY-NC-SA 4.0 for the output, attribution), handover.

## 7. Rules of the user (from the other projects of the user)

- Ask with options (clickable choices, the recommended one first); never guess values; official wording wins.
- Commits only with the GitHub noreply address of the account schi-cm (`git config user.email` must show
  187289049+schi-cm@users.noreply.github.com), no co-author line, no mention of Claude; push to origin after a
  commit only when the user agreed to pushing in this repository.
- Never use account data (name, e-mail) in files, requests or headers; neutral User-Agent (`dlr-to-lxd/0.1`).
- Downloads only after naming file, source and size.
- Test on small cuts (minutes), not on the whole day, unless the user asks for a measurement.
- Correctness before speed: an optimisation must keep the results identical.
