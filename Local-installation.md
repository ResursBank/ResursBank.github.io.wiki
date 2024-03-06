# Install

1. Clone this repository locally.
2. Install **Ruby**: https://www.ruby-lang.org/en/documentation/installation/
3. Install**Bundler** (basically a package management tool for Ruby): https://bundler.io/
4. Create a **Gemfile** in your local repository root, containing the following:

**NOTE** Open this document in edit mode to copy the code below, wiki would let me format properly and I gave up.

source "https://rubygems.org"
gem "github-pages", "~> 231", group: :jekyll_plugins
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
gem "wdm", "~> 0.1.1", :platforms => [:mingw, :x64_mingw, :mswin]
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]
gem "just-the-docs"
gem "webrick", "~> 1.8"


5. Execute the command **bundle** in your repository root. If any problems arise, please document them here as you fix them.
6. Execute the command **bundle exec jekyll serve**. If any problems arise, please document them here as you fix them.
7. Go to http://127.0.0.1:4000
