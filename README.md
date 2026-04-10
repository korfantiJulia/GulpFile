# GulpFile

// Імпорт необхідних функцій і плагінів з Gulp та інших бібліотек
const { src, dest, watch, series } = require("gulp");
const sass = require("gulp-sass")(require("sass"));
const browserSync = require("browser-sync").create();
const postcss = require("gulp-postcss");
const autoprefixer = require("autoprefixer");
const cssnano = require("cssnano");

// Об'єкт із шляхами до файлів проєкту для легкого доступу та управління
const PATH = {
  scss: "./assets/scss/style.scss",
  scssAll: "./assets/scss/**/*.scss",
  css: "./assets/css/",
  html: "./*.html",
  js: "./assets/js/**/*.js"
};

// Масив плагінів PostCSS для використання у задачах
const PLUGINS = [
autoprefixer() // Автоматично додає вендорні префікси до CSS
mqpacker({ sort: sortCSSmq }) // Групує та сортує медіа-запити ];

// DEV (разработка)
function stylesDev() {
  return src(PATH.scss, { sourcemaps: true })
    .pipe(sass().on("error", sass.logError))
    .pipe(postcss([autoprefixer()]))
    .pipe(dest(PATH.css, { sourcemaps: "." }))
.pipe(browserSync.stream());
}

// PROD (сжатый CSS)
function stylesBuild() {
  return src(PATH.scss)
    .pipe(sass().on("error", sass.logError))
    .pipe(postcss([autoprefixer(), cssnano()]))
    .pipe(dest(PATH.css));
}

// Функція для ініціалізації BrowserSync
function server() {
  browserSync.init({
    server: {
      baseDir: "./"
    }
  });
}

// Функція для спостереження за змінами у файлах
function watcher() {
  watch(PATH.scssAll, stylesDev);
  watch(PATH.html).on("change", browserSync.reload);
  watch(PATH.js).on("change", browserSync.reload);
}

// exports
exports.dev = series(stylesDev, server, watcher);
exports.build = stylesBuild;
exports.default = exports.dev;
