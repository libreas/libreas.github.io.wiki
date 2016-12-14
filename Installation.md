See:

http://blog.zerosharp.com/clone-your-octopress-to-blog-from-two-places/

Get sources!

```
git clone -b source https://github.com/libreas/libreas.github.io.git libreas
cd libreas/
git clone https://github.com/libreas/libreas.github.io.git _deploy
```

Install ruby libraries

```
gem install bundler
bundle install
```

Generate 

```
bundle exec rake generate
```

Preview

```
bundle exec rake preview
```