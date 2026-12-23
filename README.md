# lukhed_basic_utils

Basic utility functions for Python projects: files and paths, dates, web requests, API key
storage, GitHub-as-storage, SQL, and charts. The base library for the other lukhed packages.

## Installation

```bash
pip install lukhed-basic-utils
```

## Modules

| Module | What it's for |
|---|---|
| [`osCommon`](#oscommon-and-filecommon) | OS-agnostic paths, directories, copying and deleting files |
| [`fileCommon`](#oscommon-and-filecommon) | Read and write JSON, CSV and text files |
| [`timeCommon`](#timecommon) | Timestamps, date offsets, format and timezone conversion |
| [`requestsCommon`](#requestscommon) | HTTP requests, JSON responses, BeautifulSoup parsing |
| [`githubCommon`](#githubcommon) | `GithubHelper` (a GitHub repo as storage) and `KeyManager` (API key storage) |
| [`classCommon`](#classcommon) | `LukhedAuth`, a base class that gives any API wrapper managed keys |
| [`sqlCommon`](#sqlcommon) | `SqlHelper` (MySQL) and `PostgresSqlHelper` |
| `stringCommon`, `listWorkCommon`, `mathCommon` | String, list and number helpers |
| `chartJsCommon`, `matplotlib*` | Chart.js chart configs and matplotlib chart helpers |

## osCommon and fileCommon

```python
from lukhed_basic_utils import osCommon as osC
from lukhed_basic_utils import fileCommon as fC

path = osC.create_file_path_string(['data', 'scores.json'])   # <working dir>/data/scores.json
osC.check_create_dir_structure(['data'])                       # creates ./data if missing

fC.dump_json_to_file(path, {'team': 'ravens', 'score': 27})
scores = fC.load_json_from_file(path)

files = osC.return_files_in_dir_as_strings(osC.create_file_path_string(['data']), return_file_names_only=True)
```

## timeCommon

```python
from lukhed_basic_utils import timeCommon as tC

tC.create_timestamp()                                  # '20261223143005' (%Y%m%d%H%M%S)
tC.get_today_date(convert_to_string_format='%Y-%m-%d')
tC.get_date_offset_from_today(-7, convert_to_string_format='%Y%m%d')
tC.convert_date_format('20261223', from_format='%Y%m%d', to_format='%m-%d-%Y')
```

## requestsCommon

```python
from lukhed_basic_utils import requestsCommon as rC

data = rC.request_json('https://api.example.com/items', params={'limit': 10})
soup = rC.get_soup('https://example.com', add_user_agent=True)
```

## githubCommon

Both classes walk you through setup on first use: a GitHub personal access token, stored in
`lukhedConfig/` in your working directory.

**GithubHelper**: read and write files in a repo, e.g. to share config across machines.

```python
from lukhed_basic_utils.githubCommon import GithubHelper

gh = GithubHelper(project='my_project', repo_name='my-config-repo')
config = gh.retrieve_file_content('config.json')
gh.create_update_file('config.json', {'last_run': '20261223'})
```

**KeyManager**: store an API key once, then load it by name on any machine. `'local'` keeps it in
`lukhedConfig/`; `'github'` keeps it in a private repo, so every machine you use can reach it.

```python
from lukhed_basic_utils.githubCommon import KeyManager

km = KeyManager('my_api', config_file_preference='github')   # first run prompts for the key
key = km.key_data
```

## classCommon

`LukhedAuth` is the base class the other lukhed libraries use for their API wrappers. Subclass
it and your wrapper's keys are set up once and loaded from `self._auth_data` after that.

```python
from lukhed_basic_utils.classCommon import LukhedAuth

class MyApi(LukhedAuth):
    def __init__(self, key_management='github'):
        super().__init__('my_api', key_management=key_management)
        if self._auth_data is None:                  # first run: ask once, store it
            self._auth_data = {'token': input('API token: ')}
            self.kM.force_update_key_data(self._auth_data)
```

## sqlCommon

Connection details (host, user, password) are stored the same way, under a project name, so you
enter them once.

```python
from lukhed_basic_utils.sqlCommon import SqlHelper   # or PostgresSqlHelper

db = SqlHelper('my_db_project', 'my_database', key_management='local')
db.create_table('scores', ('team', 'VARCHAR(50)'), ('points', 'INT'), include_id=True)
db.insert_data('scores', ['team', 'points'], ['ravens', 27])
rows = db.query_table_by_columns('scores', ('team', 'ravens'))
```

## License

MIT
