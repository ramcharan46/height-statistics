# Height Statistics — PRO-C104

Three scripts calculate mean, median and grouped mode from the second column of the bundled SOCR height and weight dataset.

## Setup and usage

Use Python 3 and run commands from the repository root.

The mode script uses the midpoint of the most frequent height range. The median script sorts the CSV values as text before converting the middle entries to numbers.

```sh
python mean.py
python median.py
python mode.py
```

## Repository contents

- [datasets_666227_1173983_SOCR-HeightWeight.csv](datasets_666227_1173983_SOCR-HeightWeight.csv)
- [mean.py](mean.py)
- [median.py](median.py)
- [mode.py](mode.py)
