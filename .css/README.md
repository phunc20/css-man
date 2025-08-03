There are `class`, `id`, etc. in an HTML file. In the corresponding CSS file,
special characters are used to refer to these.

- `class` corresponds to `.` (dot)
- `id` corresponds to `#`

For example

- `<legend class="category">先點選要尋找的歌手類別</legend>`
  ```css
  legend.category {
    font-size: 1.125rem;
    /*text-align: left;*/
    color: #708287;
  }
  ```
- `<div id="songs-container">`
  ```css
  div#songs-container {
    /*margin-bottom: 30px;*/
    margin: 30px;
    max-height: 30rem;
    overflow-y: auto;
  }
  ```
