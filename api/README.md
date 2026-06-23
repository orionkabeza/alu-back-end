# alu-back-end

Python scripts that consume the [JSONPlaceholder](https://jsonplaceholder.typicode.com)
REST API to gather employee TODO data and export it to different data
structures (stdout, CSV, JSON).

## Directory: `api`

| File | Description |
| --- | --- |
| `0-gather_data_from_an_API.py` | Display a given employee's TODO progress on stdout. |
| `1-export_to_CSV.py` | Export a given employee's tasks to `USER_ID.csv`. |
| `2-export_to_JSON.py` | Export a given employee's tasks to `USER_ID.json`. |
| `3-dictionary_of_list_of_dictionaries.py` | Export all employees' tasks to `todo_all_employees.json`. |

## Usage

```
python3 0-gather_data_from_an_API.py <employee_id>
python3 1-export_to_CSV.py <employee_id>
python3 2-export_to_JSON.py <employee_id>
python3 3-dictionary_of_list_of_dictionaries.py
```

## Requirements

- Python 3
- `requests` module (`pip install requests`)
