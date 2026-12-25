# **amf-location-data** <a href='https://py.sportsdataverse.org'><img alt="sportsdataverse-py logo" src='https://raw.githubusercontent.com/sportsdataverse/sportsdataverse-py/main/docs/static/img/sdv-py-logo.png' align="right" width="20%" min-width="100px"/></a>

**StatsBomb's open football tracking data as one table per game, 30 frames a second.**

<!-- badges: start -->

[![parquet](https://img.shields.io/github/actions/workflow/status/sportsdataverse/amf-location-data/update_statsbomb_data_parquet.yml?branch=main&label=parquet&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/amf-location-data/actions/workflows/update_statsbomb_data_parquet.yml?query=branch%3Amain)
[![csv](https://img.shields.io/github/actions/workflow/status/sportsdataverse/amf-location-data/update_statsbomb_data_csv.yml?branch=main&label=csv&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/amf-location-data/actions/workflows/update_statsbomb_data_csv.yml?query=branch%3Amain)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg?style=for-the-badge)](https://github.com/sportsdataverse/amf-location-data/blob/main/LICENSE)
[![Contributors](https://img.shields.io/github/contributors/sportsdataverse/amf-location-data?style=for-the-badge)](https://github.com/sportsdataverse/amf-location-data/graphs/contributors)
[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/amf-location-data?logo=github&style=for-the-badge)](https://github.com/sportsdataverse/amf-location-data)
[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

<!-- badges: end -->

This repository turns the player tracking data that StatsBomb shares in
[amf-open-data](https://github.com/statsbomb/amf-open-data) into flat tables, one file per NFL game. The layout is close to
the NFL Big Data Bowl files, with 30 frames a second instead of 10.

**StatsBomb's terms apply.** Use of this data is bound by the
[StatsBomb Public Data User Agreement](https://github.com/statsbomb/amf-open-data/blob/main/LICENSE.pdf). Read it before you
publish anything made from these files.

## **Pipeline diagram**

```mermaid
flowchart LR
    S[statsbomb/amf-open-data] --> C[check_data_advalibility.py]
    C -->|a game with no file| P[parse_statsbomb_data.py]
    P --> F[statsbomb/ on the runner]
    F --> R1[amf_tracking_parquet release]
    F --> R2[amf_tracking_csv release]
```

## **What it produces**

| Release | One file per game | Notes |
|---|---|---|
| [amf_tracking_parquet](https://github.com/sportsdataverse/amf-location-data/releases/tag/amf_tracking_parquet) | `{game_id}.parquet` | Much smaller; use this one if you can |
| [amf_tracking_csv](https://github.com/sportsdataverse/amf-location-data/releases/tag/amf_tracking_csv) | `{game_id}.csv` | The same rows as text |

- `{game_id}` is the nflverse id, such as `2020_04_LAC_TB`.
- Each row is one player in one frame. The files have 45 columns.
- The last check for new games ran on November 18, 2024.

### **Columns**

Most columns follow the names in StatsBomb's own
[tracking dictionary](https://github.com/statsbomb/amf-open-data/blob/main/doc/full_tracking_dictionary.pdf). Each row is
one player's location in one frame, in both the `.parquet` and the `.csv` files.

| c_name   | c_datatype | c_description   | c_example   |
| -- | -- | -- | -- |
| season   | int   | The NFL season this play/frame occurred in.   | `2020`   |
| season_id   | int   | Statsbomb's unique identifier for the season this play is from.   | `90`   |
| season_name   | str   | Statsbomb's name for this specific season.   | `"2020/2021"`   |
| game_id   | int   | Statsbomb's unique identifier for the game this play is from.   | `1503728`   |
| nfl_game_id   | str   | The NFL GSIS unique identifier for the game this play is occurring in.   | `"2020_04_LAC_TB"`   |
| nfl_old_game_id   | int   | An older game ID system used by NFL GSIS. Only here for compatibility reasons, and if you can, use `[nfl_game_id]` instead.   | `2020100407`   |
| competition_id   | int   | Statsbomb's unique identifier for the league this play is from.   | `1409`   |
| competition_name   | str   | The name of the leauge this play is from.   | `"NFL"`, `"NCAA"`   |
| game_date   | date   | The date of the game.   | `"2020-09-20"`   |
| play_quarter   | int   | The quarter this play occurred in.   | `1`, `2`, `3`,`4`   |
| team_id   | int   | Statsbomb's unique identifier for the league this play is from.   | `1000947`   |
| nfl_team_id   | str   | The team ID (abbreviation) of the team the player being focused on in this frame.   | `"TB"`, `"LAC"`   |
| play_uuid   | uuid   | Statsbomb's unique identifier for this specific play.   | `5f93de4d-126a-43cc-8edc-a3119eaff859` |
| gsis_play_id   | int   | NFL GSIS' identifier for this play. This is not a unique identifer. Multiple games can have the exact same `[gsis_play_id]`.   | `56`   |
| play_yardline   | int   | The line of scrimage for this play. Where `25` means that it is on the offensive team's 25 yard line, while `95` means that the offense only needs to travel 5 additional yards to score a touchdown.   | `25`, `95`   |
| offense_left_to_right   | bool   | Boolean flag indicating if the offense is traveling from left to right (A.K.A.: offense needs to travel in a positive X direction to gain a first down/score a touchdown), or right to left (A.K.A.: offense needs to travel in a negative X direction to gain a first down/score a touchdown.) | `TRUE`, `FALSE`   |
| play_direction   | str   | Similar to `[offense_left_to_right]`. Intended to mirror the `[playDirection]` column found in NFL Big Data Bowl (BDB) tracking datasets.   | `"left"`, `"right"`   |
| game_clock   | int   | The number of seconds left in the quarter at the time the ball is snapped for this play   | `900`, `820`   |
| player_id   | int   | Statsbomb's unique identifier for the player being focused on in this frame.   | `1003205`   |
| gsis_player_id   | int   | The NFL GSIS unique identifier for the player being focused on in this play.   | `35481`   |
| position_code   | str   | The abbreviation of the position for this player being focused on in this frame.   | `"TE"`   |
| player_jersey_number   | int   | The jersey number for the player being focused on in this frame.   | `87`   |
| player_name   | str   | The name of the player being focused on in this frame.   | `"Rob Gronkowski"`   |
| on_camera_ratio   | decimal   | The ratio on how often this player is visible in the play on camera. An `[on_camera_ratio]` of `0.88` means that the player was visible on camera for 88% of all frames for this play.   | `0.88`   |
| player_coverage_count   | int   | The number of players covered by Statsbomb in this play.   | `18`, `22`   |
| calibration_fault_ratio | decimal   | The proportion of frames with potential issues with calibration   | `0`, `0.5`   |
| track_id   | uuid   | Statsbomb's unique identifier for this specific frame.   | `6e308f9e-b049-45fd-b8d0-bc656d0eceb3` |
| frame_num   | int   | The numbered frame this row is for this player for this play. This starts at `0`, and incriments by one for every frame.   | `0`, `1`, ..., `379`   |
| timestamp   | int   | The timestamp (in milliseconds), from the video this tracking data was sourced from, that this frame occurs at.   | `56933333`   |
| tracking_framerate   | int   | The framerate for the tracking data. 30 means that the tracking data is running at 30 frames per second. For comparison, the tracking data seen in NFL BDB competitions run at 10 frames per second.   | `30`   |
| time_since_last_frame   | float   | The time (in seconds) that has elapsed since the previous frame.   | `0.033`  |
| play_start_timestamp   | int   | The timestamp (in milliseconds), from the video this tracking data was sourced from, of when the tracking data for this play starts at.   | `44330675`   |
| play_end_timestamp   | int   | The timestamp (in milliseconds), from the video this tracking data was sourced from, of when the tracking data for this play ends at.   | `59005108`   |
| player_start_timestamp  | int   | The timestamp (in milliseconds), from the video this tracking data was sourced from, of when the tracking data for this play starts at, for this player.   | `44300000`   |
| player_end_timestamp   | int   | The timestamp (in milliseconds), from the video this tracking data was sourced from, of when the tracking data for this play ends at, for this player.   | `57200000`   |
| time_since_snap   | decimal   | The number of seconds before or after the ball is snapped, and the actual play starts. If `[time_since_snap]` is negative, this frame occurs before the ball is snapped, and if `[time_since_snap]` is positive, the ball has already been snaped for this play.   | `-8.147`, `-1.081`, `1.186`, `3.053` |
| x   | decimal   | The static X coordinate for this player in this frame. This is similar to the `[x]` column seen in NFL BDB tracking datasets. This should be a number between `0` and `120`.   | `19.51`   |
| y   | decimal   | The static Y coordinate for this player in this frame. This is similar to the `[y]` column seen in NFL BDB tracking datasets. This should be a number between `0` and `53.3`.   | `33.89`   |
| ngs_x   | decimal   | A transformed NFL Next Gen Stats (NGS) x coordinate for this player in this frame.   | `207.06`   |
| ngs_y   | decimal   | A transformed NFL Next Gen Stats (NGS) y coordinate for this player in this frame.   | `233.34`   |
| player_speed   | float   | The speed of this player in this frame, in yards per second (yds/s). This is calculated by taking the location of this player in frame `n`, determining the distance between frame `n` and frame `n-5`, and the time elapsed between frame `n` and frame `n-5`.   | `2.839106489`, `3.091235808`   |
| player_acceleration   | float   | The acceleration of this player in this frame, in yards per second (yds/s^2).   | `-1.04862012`, `1.483138115`   |
| player_distance   | float   | The distance traveled by this player (in yards) from frame `n-1` to frame `n`.   | `0.098488578`   |
| player_orientation   | float   | The orientation of the player, in degrees, where 0° is facing positive Y.   | `338.4046896`   |
| player_direction   | float   | The direction the player is traveling, in degrees, where 0° is facing positive Y.   | `336.037511`   |

## **Usage**

### **Load a game**

```python
import pandas as pd

url = (
    "https://github.com/sportsdataverse/amf-location-data/releases/download/"
    "amf_tracking_parquet/2020_04_LAC_TB.parquet"
)
game = pd.read_parquet(url)
game.shape
# (698639, 45)
```

### **Parse the missing games yourself**

```sh
pip install pandas pyarrow requests tqdm bs4 lxml
python check_data_advalibility.py -parquet   # or -csv
```

The script looks for each game in the release and parses only the ones that are missing, into `statsbomb/`. It checks
every season on days 1 to 8 of a month, and one season picked at random on other days. It uploads nothing.

## **Repository layout**

<!-- BEGIN GENERATED: layout -->

```
amf-location-data/
```

<!-- END GENERATED: layout -->

There are no data folders: everything sits at the top level, and the tables are in the releases. `column_descriptors.csv`
lists every column. The workflows are in `.github/workflows/`.

## **Reports & explainers**

- [column_descriptors.csv](column_descriptors.csv): the column table above, as a file.
- [StatsBomb's tracking dictionary](https://github.com/statsbomb/amf-open-data/blob/main/doc/full_tracking_dictionary.pdf):
  the source's own description of its data.

<!-- BEGIN GENERATED: reports -->

| Report | What it is | Last updated |
|---|---|---|
| _none yet_ | — | — |

<!-- END GENERATED: reports -->

## **Automation & status**

Two workflows, one for each format, are set to run every day at 07:59 UTC and upload new games to the releases. They also
run on a push or pull request to `main`, so put `[skip ci]` in the commit message of a change that should not start them.

<!-- BEGIN GENERATED: status -->

| workflow | schedule | last run |
|---|---|---|
| [![update_statsbomb_data_csv.yml](https://github.com/sportsdataverse/amf-location-data/actions/workflows/update_statsbomb_data_csv.yml/badge.svg)](https://github.com/sportsdataverse/amf-location-data/actions/workflows/update_statsbomb_data_csv.yml) | daily 07:59 UTC | no recent run |
| [![update_statsbomb_data_parquet.yml](https://github.com/sportsdataverse/amf-location-data/actions/workflows/update_statsbomb_data_parquet.yml/badge.svg)](https://github.com/sportsdataverse/amf-location-data/actions/workflows/update_statsbomb_data_parquet.yml) | daily 07:59 UTC | no recent run |

<!-- END GENERATED: status -->

## **Consumers**

No SportsDataverse package loads these files. Read them from the releases, as above.

Related repositories: [statsbomb/amf-open-data](https://github.com/statsbomb/amf-open-data), the source.

## **Stage inventory**

| Script | What it does |
|---|---|
| `check_data_advalibility.py` | Finds games with no release file and has them parsed |
| `parse_statsbomb_data.py` | Reads one game from StatsBomb and builds the table |

## **Maintainer setup**

The scripts need Python 3.12 and the packages above. Reading needs no key. The upload runs only in the workflows, which
write to this repository's releases with the token GitHub gives them.

## **The SportsDataverse**

`amf-location-data` is part of the [SportsDataverse](https://sportsdataverse.org/), a set of
open-source packages for sports data. It holds the tracking files in this repository's own releases.

| Package | Sport / Scope |
|---|---|
| [**cfbfastR**](https://cfbfastR.sportsdataverse.org/) | College football |
| [**hoopR**](https://hoopR.sportsdataverse.org/) | Men's basketball (NBA and NCAA) |
| [**wehoop**](https://wehoop.sportsdataverse.org/) | Women's basketball (WNBA and NCAA) |
| [**fastRhockey**](https://fastRhockey.sportsdataverse.org/) | Hockey (NHL and PWHL) |
| [**baseballr**](https://billpetti.github.io/baseballr/) | Baseball (MLB, MiLB, NCAA) |
| [**softballR**](https://github.com/sportsdataverse/softballR) | College softball |
| [**oddsapiR**](https://oddsapiR.sportsdataverse.org/) | Sports betting odds |
| [**recruitR**](https://recruitR.sportsdataverse.org/) | College football recruiting |
| [**usfootballR**](https://usfootballR.sportsdataverse.org/) | US soccer |
| [**cfbseedR**](https://cfbseedR.sportsdataverse.org/) · [**cfb4th**](https://cfb4th.sportsdataverse.org/) | CFB playoff simulation · fourth-down decisions |
| [**cfbplotR**](https://cfbplotR.sportsdataverse.org/) · [**sdvplotR**](https://sdvplotR.sportsdataverse.org/) · [**sportyR**](https://sportyR.sportsdataverse.org/) | Logos, colors, tables · playing surfaces |
| [**sportsdataverse-R**](https://r.sportsdataverse.org/) | Umbrella R metapackage |
| [**sportsdataverse-py**](https://py.sportsdataverse.org/) · [**sportsdataverse.js**](https://js.sportsdataverse.org/) | Python and Node.js |

See the full ecosystem at [sportsdataverse.org](https://sportsdataverse.org/).

## **Follow the [SportsDataverse](https://x.com/SportsDataverse) on X and star this repo**

[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/amf-location-data.svg?color=eee&logo=github&style=for-the-badge&label=Star%20amf--location--data&maxAge=2592000)](https://github.com/sportsdataverse/amf-location-data)

## **Our Authors**

- [Saiem Gilani](https://x.com/saiemgilani)
  <a href="https://x.com/saiemgilani" target="blank"><img src="https://img.shields.io/twitter/follow/saiemgilani?color=blue&label=%40saiemgilani&logo=x&style=for-the-badge" alt="@saiemgilani" /></a>
  <a href="https://github.com/saiemgilani" target="blank"><img src="https://img.shields.io/github/followers/saiemgilani?color=eee&logo=Github&style=for-the-badge" alt="@saiemgilani" /></a>

## **Citations**

To cite this data in publications, please use:

```bibtex
@misc{amf_location_data,
  author = {Gilani, Saiem},
  title = {amf-location-data: football tracking data for the SportsDataverse},
  url = {https://github.com/sportsdataverse/amf-location-data},
  year = {2026}
}
```

## **License**

The data in this repository and its releases is licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE). You may share and adapt SportsDataverse's part of it for any purpose, including commercially, as long as you give credit. Suggested credit: "Data: SportsDataverse (sportsdataverse.org), CC BY 4.0."

The license covers SportsDataverse's rights in the data: how it was collected, cleaned, joined and modeled. It doesn't grant rights a source holds itself, such as league or team names and logos or a provider's own terms, and it doesn't cover betting lines or odds that appear in the data.

How this applies to private research, commercial use and upstream providers' terms: see [DATA-USE.md](https://github.com/sportsdataverse/sportsdataverse-data/blob/main/DATA-USE.md).
