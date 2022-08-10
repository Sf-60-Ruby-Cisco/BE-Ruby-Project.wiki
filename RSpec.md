# RSpec

RSpec is a testing tool for Ruby. It is the most frequently used testing library for Ruby in production applications. Even though it has a very rich and powerful DSL (domain-specific language), at its core it is a simple tool which you can start using rather quickly. 


### Setting Up RSpec
In your Gemfile simply add:

```
# Gemfile

source "https://rubygems.org"
gem "rspec"
```
note: "#" stands for filename, below it are it's contents. <br/>
      "$" stands for the terminal commands.

After that in the terminal we need to run the following command:

```
$ bundle install --path .bundle
```

### Writing the first RSpec

By convention, tests written with RSpec are called “specs” (short for “specifications”) and are stored in the project’s spec directory. That is why we are going to create one too if it doesn't exist already.

```
mkdir spec
```

In the spec directory we should create a file ending in "spec" and in that file is the test code that we are going to run. For example:

```
# spec/string_calculator_spec.rb
require "string_calculator"

describe StringCalculator do
end
```

Now before we run it, we need to create a new file in the "lib" dir with same name as the "require" one in the spec file, in our case "string_calculator".

```
# lib/string_calculator.rb
class StringCalculator
end
```

If we run the spec now we should see that we have a working connection with the spec and the file.
```
$ bundle exec rspec
```

Note: at some point there will always be more that one files in the spec dir if you intend to use it, so in order run a specific spec we have to select it. For example:
```
$ bundle exec rspec ./spec/string_calculator_spec.rb --format documentation
```
This is going to access the spec directory from the root directory of the project, run the "string_calculator_spec.rb" test file and have a "--format documentation", which is going to look something like this depending on the test you have writen:

```
StringCalculator
  .add
    two numbers
      given '2.4,4'
        returns 6.4
      given '17,100'
        returns 117.0

Finished in 0.00162 seconds (files took 0.0912 seconds to load)
2 examples, 0 failures
```

#### For further reading you could check:

[Gemfile syntax](http://bundler.io/gemfile.html)<br/>
[RSpec: basic structure](https://relishapp.com/rspec/rspec-core/v/3-9/docs/example-groups/basic-structure-describe-it)<br/>
[RSpec: expectations](https://relishapp.com/rspec/rspec-expectations/docs)<br/>
[RSpec: built-in matchers](https://relishapp.com/rspec/rspec-expectations/v/3-9/docs/built-in-matchers)
