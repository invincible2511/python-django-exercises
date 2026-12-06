# python-django-exercises

Short Python and Django practice exercises from 2022, written while preparing for interview-style coding questions.

## Contents

| File | What it is |
| --- | --- |
| `Django_and problems/Problem1.py` | `group_by_owners`: turn a `{file: owner}` dict into `{owner: [files]}` with `defaultdict` |
| `Django_and problems/Problem3.py` | `find_roots`: roots of a quadratic equation using `numpy.roots` |
| `Django_and problems/register_login/home/admin.py`, `apps.py` | Fragment of a Django app that shows an `Account` profile inline on the built-in User admin page |

## Tech stack

Python 3, NumPy (Problem 3), Django (admin fragment).

## How to run

```bash
cd "Django_and problems"
python Problem1.py
pip install numpy && python Problem3.py
```

## Notes

- These are practice snippets, not a project.
- The `register_login` folder holds only two files of a larger Django app. Its `Account` model and project settings are not in the repository, so it does not run on its own.
- `Problem3.py` returns NumPy floats, and complex numbers when the discriminant is negative.
