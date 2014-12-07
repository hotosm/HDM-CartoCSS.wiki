1. Clone this dir: `git clone https://github.com/hotosm.HDM-CartoCSS.git`

1. Symlink it in your MapBox/project directory with the name `hdm`:

  ```
  ln -s path/to/hdm path/to/Documents/Mapbox/project/
  ```

1. Rename `cartocc.json.sample` to `cartocc.json` and adapt it

1. run `cartocc hdm`: this will create a `project.mml` file with correct local config in the project dir

1. Run tilemill