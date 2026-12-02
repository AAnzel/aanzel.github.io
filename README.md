How to run:

```sh
bundle config set --local path vendor/bundle

sudo bundle update
sudo bundle install
bundle exec jekyll build
bundle exec jekyll serve
```

`magick -density 300 input.pdf -background white -alpha remove -alpha off -resize 1920x -quality 100 output.webp`
