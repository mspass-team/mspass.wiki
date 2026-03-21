# The Use of Black Formatter

The python code in the mspass repo uses the [Black code style](https://black.readthedocs.io/en/stable/the_black_code_style/current_style.html). 
It also uses the [reviewdog](https://github.com/reviewdog/reviewdog) in Github Actions to review the formatting issues. 
Because this setup can get overwhelming when there are too many formatting issues, we recommend running the Black formatter locally before submitting your code.
All you need is the install Black and run it.
Black requires Python 3.6.0+ with pip installed :
```
$ pip install black
```
It is very simple to use black. Run the below command in the terminal.
```
$ black [file or directory]
```
This will reformat your code using the Black code style.

# Workflow on Managing Dependencies

1. Add/remove a dep in `pyproject.toml`
2. Run `python sync_dependencies.py --update` — `meta.yaml` and `conda_build.sh` update automatically
3. CI fails if you forget step 2

For special cases (conda renames, pip-only packages, conda-only C libraries), edit `dependency_map.toml` and re-run `--update`.
