# pandas

`pandas` is a Python library that holds tabular data in a DataFrame and labeled one-dimensional data in a Series. It does not plot by itself (that is matplotlib or seaborn), it does not run SQL, and it does not replace a database for concurrent writes. You import it, then call methods on the objects it returns. The usual import is `import pandas as pd`. This chapter assumes a recent pandas (2.x) on CPython 3. macOS and Linux behave the same. There is no BusyBox equivalent. Most methods return a new object or `None` when they modify in place. An exception (KeyError, ValueError, TypeError) is the failure mode. A successful call that produces an empty DataFrame is not an exception.

Basic form: import pandas as pd

A DataFrame is the main container. Columns have names. Rows have an index (by default a RangeIndex starting at 0). You select with `[]`, `.loc`, or `.iloc`. Chained indexing (`df['col'][0]`) can surprise you. Prefer `.loc` or `.iloc` for assignment. A Series is what you get when you pick one column. Many methods have an `inplace` argument; the default is `False`, which returns a new object.

## Read a CSV file
Also asked as: pd.read_csv; load a csv; pandas read file; import csv to dataframe; read_csv encoding
`pd.read_csv('file.csv')` reads a comma-separated file into a DataFrame. The first row becomes column names unless you pass `header=None`. `sep` changes the delimiter. `encoding` matters for non-UTF-8 files. The result is a DataFrame. Dates stay strings unless you pass `parse_dates`.

```python
df = pd.read_csv('file.csv')
```

People pass a path that does not exist and get `FileNotFoundError`. People also expect it to infer every type correctly. A column of numbers with one letter becomes object (string). Pass `dtype` or clean later. An extra unnamed column usually means a trailing comma in the header. `index_col=0` uses the first column as the index instead of a data column.

## Look at the first or last rows
Also asked as: df.head; df.tail; preview dataframe; first 5 rows; pandas show sample
`df.head()` prints the first 5 rows. `df.head(20)` prints 20. `df.tail()` is the end. These return a DataFrame, so you can assign them. They do not modify the original. `df.sample(5)` gives random rows.

```python
df.head()
```

People call `head` and think the DataFrame is now smaller. It is not. The display is truncated in a notebook for wide frames. `df.shape` tells you the real size. `head` on an empty DataFrame returns an empty DataFrame with the same columns. It does not error.

## Select one column
Also asked as: df['column']; get a series; pandas column; select column by name; df.column
`df['name']` returns a Series. `df.name` does the same if the name is a valid attribute and does not collide with a method. The Series keeps the index. Assigning to `df['name']` replaces or creates the column.

```python
df['name']
```

People write `df['name']` and expect a one-column DataFrame. They get a Series. Wrap it: `df[['name']]`. People also use attribute access on a column named `shape` or `count` and get the method instead. Brackets are safer. A missing name raises `KeyError`. Check `df.columns` first.

## Select several columns
Also asked as: df[['a','b']]; select multiple columns; pandas subset columns; list of columns
Pass a list inside the brackets. `df[['a', 'b']]` returns a DataFrame with those columns, in the order you listed. A single string would have returned a Series. The list can be a variable.

```python
df[['a', 'b']]
```

People pass a tuple or forget the inner brackets and get a KeyError or a Series. The outer brackets are indexing. The inner list is the key. Order in the list becomes the order in the result. A name that does not exist raises `KeyError`. Duplicate names in the list produce duplicate columns in the result.

## Filter rows with a condition
Also asked as: df[df['col'] > 0]; boolean indexing; pandas filter rows; select where; query rows
`df[df['col'] > 0]` keeps rows where the condition is True. The condition is a boolean Series aligned on the index. You can combine with `&` (and), `|` (or), and `~` (not). Parentheses are required around each comparison because of precedence.

```python
df[df['col'] > 0]
```

People write `df[df['col'] > 0 and df['other'] < 5]` and get an error. `and` does not work on Series. Use `&`. People also assign into a filtered frame and get `SettingWithCopyWarning` or a silent no-op. Filter, then assign with `.loc`, or assign on the original with `.loc`. An all-False condition returns an empty DataFrame with the same columns. It does not raise.

## Select by label with loc
Also asked as: df.loc; label indexing; loc rows and columns; pandas loc; select by name
`.loc` selects by label. `df.loc[row_label, col_label]` returns the cell. `df.loc[row_label]` returns the row as a Series. Slices are inclusive on both ends. A list of labels works. Boolean arrays work too.

```python
df.loc[df['col'] > 0, 'name']
```

People use `.loc` with an integer position and get the wrong row or a KeyError if that label does not exist. Positions are `.iloc`. People also slice with `.loc` and are surprised the end label is included. That is different from normal Python slices. A missing label raises `KeyError`. `.loc` on a boolean Series that has a different index aligns and may produce NaNs or unexpected rows.

## Select by position with iloc
Also asked as: df.iloc; integer position; iloc rows columns; pandas iloc; select by number
`.iloc` selects by integer position, starting at 0. `df.iloc[0]` is the first row. `df.iloc[0, 1]` is the first row, second column. Slices are exclusive at the end, like normal Python. Negative numbers count from the end.

```python
df.iloc[0:5, 0:2]
```

People use `.iloc` with a column name and get `TypeError` or the wrong thing. Names are `.loc`. People also forget that `iloc` ignores the index labels. After a filter or a sort the positions change. A position past the end raises `IndexError`. `.iloc` with a boolean array is not supported the same way `.loc` is. Use positions or switch to `.loc`.

## Add or replace a column
Also asked as: df['new'] = ; add column; assign column; pandas new column; create column from others
`df['new'] = df['a'] + df['b']` creates or replaces the column. The right-hand side is aligned on the index. A scalar fills every row. A list or array must be the same length. The original DataFrame is modified.

```python
df['new'] = df['a'] + 1
```

People assign a Series with a different index and get NaNs where labels do not match. Align explicitly or use `.values` if you are sure of the order. People also do `df['new'] = df['a'] + df['b']` on a view and trigger `SettingWithCopyWarning`. Work on the original DataFrame or use `.loc[:, 'new'] = ...`. A column name that already exists is overwritten without warning.

## Drop rows or columns
Also asked as: df.drop; delete column; remove rows; dropna; pandas drop
`df.drop(columns='name')` returns a new DataFrame without that column. `df.drop(index=labels)` drops rows by label. `inplace=True` modifies the original and returns `None`. `df.dropna()` drops rows that contain any NaN. `subset` limits which columns are checked.

```python
df.drop(columns='name')
```

People call `drop` and then use the original variable, which is unchanged. Assign the result or pass `inplace=True`. People also `drop` a column that does not exist and get `KeyError` unless they pass `errors='ignore'`. `dropna` with the default drops a row if any value is missing. Pass `how='all'` to drop only completely empty rows. Dropping does not reset the index. The old labels remain.

## Handle missing values
Also asked as: df.fillna; isna; dropna; pandas NaN; missing data; fillna
`df.isna()` returns a boolean DataFrame. `df.fillna(0)` replaces NaN with 0 and returns a new object. `df.dropna()` removes rows with NaN. A sentinel such as -1 is not NaN. Pandas uses `NaN` for floating point and `None` or `pd.NA` in other dtypes depending on version.

```python
df.fillna(0)
```

People compare with `== np.nan` and get all False. Use `isna`. People also `fillna` and expect the original to change. It does not, unless `inplace=True`. Filling with a string in a numeric column upcasts the column to object. Check `df.dtypes` after. An empty string is not missing. `read_csv` turns some blanks into NaN by default. Control that with `na_values` or `keep_default_na`.

## Group and aggregate
Also asked as: df.groupby; groupby agg; pandas group by; sum by category; aggregate
`df.groupby('col')` groups rows. Calling `.sum()`, `.mean()`, or `.agg(...)` on the groupby object produces a DataFrame with the group keys as the index. `as_index=False` keeps the keys as columns. You can group by several columns.

```python
df.groupby('col')['value'].sum()
```

People group and then expect the original row order or the original index. The result has one row per group. People also select columns after aggregating in an order that drops the grouping column. Do the selection on the groupby or reset the index after. A groupby on a column with NaN drops those rows by default. Pass `dropna=False` to keep a NaN group. The aggregation excludes NaN values inside the groups for most numeric methods.

## Merge two DataFrames
Also asked as: pd.merge; df.merge; join dataframes; pandas join; left join; merge on column
`pd.merge(left, right, on='key')` joins on a column. `how='left'` keeps every row from the left. `how='inner'` keeps only matches. Suffixes are added to overlapping non-key columns. The result is a new DataFrame. Index alignment is not the same as `join`.

```python
pd.merge(df, other, on='id', how='left')
```

People merge and get more rows than expected because the key was not unique. That is a many-to-many join. Check `duplicated` on the key first. People also merge on columns that look the same but have different dtypes (int vs str) and get no matches. Convert first. A missing key column raises `KeyError`. Overlapping column names that are not keys get `_x` and `_y` suffixes. Rename before or after if that is inconvenient.

## Sort values
Also asked as: df.sort_values; sort dataframe; pandas sort by column; sort ascending; sort_index
`df.sort_values('col')` returns a new DataFrame sorted by that column. `ascending=False` reverses it. A list of columns sorts by the first, then the next. `na_position` controls where NaNs go. `sort_index` sorts by the index labels.

```python
df.sort_values('col')
```

People sort and then look at the original, which is unchanged. Assign the result. People also expect a stable sort or a particular order for ties. The sort is not guaranteed stable unless you pass `kind='mergesort'` (or `'stable'` in recent versions). Sorting a column of mixed types can raise or produce an arbitrary order. Convert to a consistent dtype first. The index is permuted with the rows. It is not reset.

## Reset or set the index
Also asked as: df.reset_index; set_index; pandas index; turn index into column; drop index
`df.reset_index()` turns the current index into a column and creates a new default index. `drop=True` discards the old index. `df.set_index('col')` makes that column the index and removes it from the columns. Both return a new object by default.

```python
df.reset_index()
```

People `set_index` and then cannot see the column anymore. It moved. Reset if you need it back. People also reset and get a column named `index` that they did not want. Pass `drop=True` or rename. A set_index on a column with duplicates produces a non-unique index, which is allowed but makes some lookups return multiple rows. Operations that expect a unique index can then surprise you.

## Change column types
Also asked as: df.astype; convert dtype; pandas to numeric; to_datetime; change column type
`df['col'].astype(int)` converts and returns a Series. `pd.to_numeric(df['col'], errors='coerce')` turns bad values into NaN. `pd.to_datetime` parses dates. Assign the result back. A conversion that cannot succeed raises unless you coerce.

```python
df['col'] = pd.to_numeric(df['col'], errors='coerce')
```

People call `astype(int)` on a column that contains NaN or a non-numeric string and get an error. Use `to_numeric` with `errors='coerce'` or fill first. People also convert to datetime without a format and get wrong dates or many NaTs. Pass `format` if you know the layout. After conversion the column dtype changes. Downstream code that expected strings can break. Check `df.dtypes`.

## Apply a function
Also asked as: df.apply; series map; pandas apply; apply lambda; vectorized
`df['col'].map(func)` or `.apply(func)` runs a function on each element of a Series. `df.apply(func, axis=1)` runs on each row. These are slower than vectorized operations. Prefer `df['a'] + df['b']` or string methods when they exist. `apply` returns a Series or DataFrame.

```python
df['col'].apply(lambda x: x.strip())
```

People `apply` a Python function over a million rows and wait. The same job is often a vectorized method or a NumPy call. People also `apply` and assign back incorrectly, getting a misaligned result. Assign the returned Series. An exception inside the applied function stops the whole call. There is no partial result. For element-wise work on strings, `df['col'].str.strip()` is the direct tool.

## String operations
Also asked as: df['col'].str; string accessor; pandas string methods; str.contains; str.lower
The `.str` accessor gives vectorized string methods. `df['col'].str.lower()` returns a Series. `str.contains('pattern')` returns a boolean Series you can use to filter. `str.split` can expand into several columns. The column must be string or object dtype. NaN stays NaN.

```python
df[df['col'].str.contains('pattern', na=False)]
```

People call `.str` on an integer column and get an error. Convert first. People also `contains` without `na=False` and the boolean Series contains NaN, which then fails in a boolean index or is treated as False in some contexts. Pass `na=False` when you want missing to mean "no match". Regex is on by default in `contains`. Pass `regex=False` for a literal.

## Save to CSV
Also asked as: df.to_csv; write csv; pandas save dataframe; to_csv index; export csv
`df.to_csv('file.csv', index=False)` writes the DataFrame. `index=False` omits the index column. `header=False` omits column names. The default includes the index, which often surprises people who open the file later. The method returns `None`.

```python
df.to_csv('file.csv', index=False)
```

People write the file and find an extra unnamed column on the next read. That was the index. Pass `index=False`. People also overwrite a file they meant to append to. `to_csv` truncates by default. There is a `mode='a'` for append, but you must handle the header yourself. A permission error or a full disk raises. The DataFrame in memory is unchanged.

## Read Excel
Also asked as: pd.read_excel; load xlsx; pandas excel; read_excel sheet; openpyxl
`pd.read_excel('file.xlsx')` reads the first sheet. `sheet_name` selects another. You need an engine such as `openpyxl` for `.xlsx`. The result is a DataFrame. Multiple sheets can be requested as a dict of DataFrames.

```python
df = pd.read_excel('file.xlsx', sheet_name='Sheet1')
```

People lack the engine and get `ImportError`. Install `openpyxl`. People also expect formulas to be evaluated. Pandas reads the cached value, not a live Excel calculation. A sheet that does not exist raises. Dates may arrive as timestamps or as numbers depending on the file and the engine. Check a few values after reading.

## Concatenate DataFrames
Also asked as: pd.concat; stack dataframes; append rows; pandas concat; vertical concat
`pd.concat([df1, df2])` stacks them vertically by default. `axis=1` places them side by side. The index is kept, so you can get duplicate index labels. `ignore_index=True` builds a new one. Columns that do not overlap become NaN in the other frame.

```python
pd.concat([df1, df2], ignore_index=True)
```

People concat and expect a clean RangeIndex. Without `ignore_index=True` the old labels remain and later `.loc` can return multiple rows. People also concat frames whose columns are in different orders and are surprised the result follows the first frame's column order, with NaNs elsewhere. Reindex or select columns first if you need a fixed layout. An empty list to `concat` raises. A list of one frame returns a copy of that frame in recent pandas.

## Rename columns
Also asked as: df.rename; rename columns; pandas rename; change column name; columns map
`df.rename(columns={'old': 'new'})` returns a new DataFrame with columns renamed. A missing old name is ignored. `df.columns = ['a', 'b', 'c']` replaces all names at once and requires the right length. Both can be done in place with care.

```python
df.rename(columns={'old': 'new'})
```

People assign to `df.columns[0]` and get an error because the index is not mutable that way. Use `rename` or replace the whole `.columns`. People also rename and keep using the old name, getting `KeyError`. The change is only in the returned object unless `inplace=True`. Duplicate new names are allowed and make selection by name return a DataFrame instead of a Series.

## Unique values and counts
Also asked as: df['col'].unique; value_counts; pandas unique; count values; nunique
`df['col'].unique()` returns a NumPy array of distinct values. `df['col'].value_counts()` returns a Series of counts, sorted descending, with the values as the index. `dropna=False` includes a count of NaN. `nunique()` returns the number of distinct values.

```python
df['col'].value_counts()
```

People expect `unique` to return a Series or a DataFrame. It returns an array. People also `value_counts` on a column with many NaNs and miss them because they are dropped by default. Pass `dropna=False`. The result of `value_counts` is sorted by count, not by the original order or by label. Sort the index if you need label order. A column of lists or dicts is unhashable and raises.

## Describe numeric columns
Also asked as: df.describe; summary statistics; pandas describe; mean std count; info
`df.describe()` returns a DataFrame of count, mean, std, min, quartiles, and max for numeric columns. `include='all'` adds object columns. `df.info()` prints dtypes, non-null counts, and memory use. Neither modifies the data.

```python
df.describe()
```

People call `describe` and expect every column. Non-numeric columns are omitted by default. People also read the count and think it is the number of rows. It is the number of non-null values. A column of all NaN shows count 0. `info` goes to stdout and returns `None`. Capture it differently if you need the text. These are summaries. They do not replace looking at `head` and `dtypes` on unfamiliar data.

## What a failed pandas call means
Also asked as: pandas KeyError; SettingWithCopyWarning; ValueError; empty dataframe; pandas exception
A `KeyError` means a column or label was missing. A `ValueError` often means lengths did not match or a conversion failed. `SettingWithCopyWarning` means you may be assigning to a copy. The DataFrame might be unchanged. An empty result is usually a successful call that matched nothing. Check `df.empty` or `len(df)`.

```python
df.loc[df['col'] > 0, 'name'] = 1
```

People ignore `SettingWithCopyWarning` and later discover the assignment vanished. Use `.loc` on the original for assignment. People also treat an empty DataFrame as an error. It is not. A merge or a filter can legitimately return zero rows. Check the shape before you assume the file was empty or the key was wrong. Most pandas errors are ordinary Python exceptions. The traceback names the line. Read the message. It usually says which key or which length was wrong.
