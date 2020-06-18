![Fathom5](https://s3.amazonaws.com/freecodecamp/wide-social-banner.png)

[![Pull Requests Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](http://makeapullrequest.com)
[![first-timers-only Friendly](https://img.shields.io/badge/first--timers--only-friendly-blue.svg)](http://www.firsttimersonly.com/)
[![Open Source Helpers](https://www.codetriage.com/freecodecamp/freecodecamp/badges/users.svg)](https://www.codetriage.com/freecodecamp/freecodecamp)
[![Setup Automated](https://img.shields.io/badge/setup-automated-blue?logo=gitpod)](https://gitpod.io/from-referrer/)

# Fathom5's Awesome Software

Tell us a little overview of what this software does. Make it short and sweet. Here is an example: 

Package haversine provides the great circle distance between two points on the surface of the earth. Points are identified by latitude and longitude, and distance results can be returned in nautical miles, statute miles, or kilometers.
Earth great circle


The curvature of the earth dictates that the shortest distance between two points cannot be a straight line between the points. The Haversine formula provides an approximation for the shortest great circle route over the surface of earth that connects the two points. In this figure the dotted yellow line is the arc of a great circle. Image courtesy USGS.
![Sample Diagram Banner](https://i.ytimg.com/vi/Zefo0uMkQ3U/maxresdefault.jpg)

## Table of Contents

- [QuickStart](#Quickstart)
- [The Learning Platform](#the-learning-platform)
- [Reporting Bugs and Issues](#reporting-bugs-and-issues)
- [Reporting Security Issues and Responsible Disclosure](#reporting-security-issues-and-responsible-disclosure)
- [Contributing](#contributing)
- [Platform, Build and Deployment Status](#platform-build-and-deployment-status)
- [License](#license)

## Installation

### If the installation is long then (DELETE THIS WHEN YOURE DONE)
Refer to the [Install Instructions][install] for instructions on installing this software 

### Otherwise add in the step by step guidelines like this: (DELETE THIS WHEN YOURE DONE)
#### Docker

Caliban executes your code inside a "container", managed by
[Docker](https://hub.docker.com/editions/community/docker-ce-desktop-mac). To get Docker:

- On MacOS, follow the installation instructions at [Docker
  Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-mac).
- On Linux, visit the [Docker installation
  instructions](https://docs.docker.com/engine/install/ubuntu/#installation-methods).

#### Python 3.7
Make sure your Python version is up to date:

```bash
$ python --version
Python 3.7.7 # should be >=3.7.0
```

If you need to upgrade:

- On MacOS, install the latest Python version from
  [python.org](https://www.python.org/downloads/mac-osx) ([direct
  link](https://www.python.org/ftp/python/3.8.3/python-3.8.3-macosx10.9.pkg)).
- On Linux, run `sudo apt-get update && sudo apt-get install python3.7`.


## Documentation

Check out the [Getting Started](#) page for a quick overview.

The documentation is divided into several sections:

* [Advanced Guides](#)
* [API Reference](#)
* [Diagrams](#)


## Dependency 
This is where we will list all of the dependencies and the version we need.

| software - version| documents |
| ------ | ------ |
| Golang 1.1 | https://golang.org/doc/go1.1 |
| node.js 12.18.0 | https://nodejs.org/dist/latest-v12.x/docs/api/ |

## QuickStart

[Install Docker](#docker), then install Caliban via pip:

```bash
pip install caliban
```

Train your first [machine learning
model](https://www.tensorflow.org/tutorials/quickstart/beginner) in 2 lines:

```bash
git clone https://github.com/google/caliban.git && cd caliban/tutorials/basic
caliban run --nogpu mnist.py
```

**Next**:

- See the [Installation](#installation-and-prerequisites) section for more detail
- Explore Caliban's more advanced features with ["Getting Started with Caliban"](#getting-started-with-caliban)
- Read the [Overview](#overview) for info on Caliban's subcommands.

Full documentation for this cool software lives at [Read The Docs](https://caliban.readthedocs.io/en/latest).


## Example

The example below shows how far I'd have to walk in my boots to go visit my
co-founder.

    package main

    import (
        "fmt"

        "github.com/FATHOM5/haversine"
    )

    func main() {
        austin := haversine.Coord{ // Austin, Texas
            Lat: 30.2672,
            Lon: -97.7431,
        }
        paloAlto := haversine.Coord{ // Palo Alto, California
            Lat: 37.4419,
            Lon: -122.1430,
        }

        nm := haversine.Distance(austin, paloAlto)

        fmt.Printf("%.1f miles is a long walk to Silicon Valley.\n", nm)

	// Output: 1286.1 miles is a long walk to Silicon Valley.
    }



## References

* https://plus.maths.org/content/lost-lovely-haversine
* https://en.wikipedia.org/wiki/Haversine_formula
* Many thanks to the original author, [umahmood](https://github.com/umahmood/haversine), for a great package to begin this fork.

## License

See [LICENSE](LICENSE.md) for rights and limitations (MIT).