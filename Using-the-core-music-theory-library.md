# Core music theory library

This document won't cover all methods, classes and details. This is more like a tour to give you an idea of what the library is capable of. To have a better vision, I invite you to check the `/specs` folder of the library.

## Setup

Add `gem 'coltrane'` to your `Gemfile` or do your thing to have this gem available. I'm sure you will know how to do it. Then you'll be able to:

```ruby
require 'coltrane'
```

Now you have the core music theory available. The Command Line Interface, Synth, Instruments library, anything else, won't be imported by default. This is by choice, to keep your application light.

You can import those using `require 'coltrane_instruments'`, `require coltrane_synth`, etc.

## Setting up tuning

The default tuning of the whole system is 440hz for A4. If you need to change, just do `Coltrane.tuning = 430`, for example.

## Main classes and some example code

### Frequency

The whole system is organized around frequencies. Frequency operations involve some logarithmic calculation so this class provides you handy methods:

#### Octaves

```ruby
Frequency[440].octave(1)
#=> 880hz
```

```ruby
Frequency[440].octave_up
#=> 880hz
```

```ruby
Frequency[880].octave_down
#=> 440hz
```

#### Intervals

Divisions between frequencies return the interval between both in `cents`. 100 cents are equivalent to 1 semitone and 2 to one tone.

```ruby
Frequency[440] / Frequency[880]
```