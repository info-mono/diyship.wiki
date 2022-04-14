<h1 align="center">Starship copycat</h1>
<p align="center">Quick guide on recreate Starship's modules</p>

## 💡 About

This guide will show you how to recreate any Starship's modules ordered by category.

> _This guide is currently based on [Starship v1.0.0 (2021-11-09)](https://github.com/starship/starship/releases/tag/v1.0.0)._

## 🔰 Basic

Because nearly all programing languages have an ability to get environment variables and output string,
you can recreate the following modules with your favorite programing language/shell:

| Module                                                                   | Shell script              |
| ------------------------------------------------------------------------ | ------------------------- |
| [Custom commands](https://starship.rs/config/#custom-commands)           | _Custom commands_         |
| [Directory](https://starship.rs/config/#directory)                       | `printf "$PWD"`           |
| [Environment Variable](https://starship.rs/config/#environment-variable) | `printf "$some_variable"` |
| [Line Break](https://starship.rs/config/#line-break)                     | `printf "\n"`             |
| [SHLVL](https://starship.rs/config/#shlvl)                               | `printf "$SHLVL"`         |

> _Displaying current directory in shell script can be enhanced with [`path_prettier`](https://github.com/NNBnh/path_prettier)._

## 🐚 Shell specific features

You can utilize [DIYship](https://github.com/info-mono/diyship) exported environment variables to recreate the following modules:

| Module                                                           | Environment variable                     |
| ---------------------------------------------------------------- | ---------------------------------------- |
| [Character](https://starship.rs/config/#character)               | `$DIYSHIP_STATUS` and `$DIYSHIP_KEYMAP`  |
| [Command Duration](https://starship.rs/config/#command-duration) | `$DIYSHIP_DURATION`                      |
| [Jobs](https://starship.rs/config/#jobs)                         | `$DIYSHIP_JOBS`                          |
| [Shell](https://starship.rs/config/#shell)                       | `$DIYSHIP_SHELL`                         |
| [Status](https://starship.rs/config/#status)                     | `$DIYSHIP_STATUS`, `$DIYSHIP_PIPESTATUS` |

> _Displaying command duration and status in shell script can be enhanced with [`ms2duration`](https://github.com/info-mono/ms2duration) and [`status2signal`](https://github.com/info-mono/status2signal)._

## 🖥️️ System informations

| Module                                                   | Shell script                                                                                             |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [Battery](https://starship.rs/config/#battery)           | `cat /sys/class/power_supply/BAT1/capacity`, `cat /sys/class/power_supply/BAT1/status` (sometime `BAT0`) |
| [Hostname](https://starship.rs/config/#hostname)         | `hostname`                                                                                               |
| [Memory Usage](https://starship.rs/config/#memory-usage) | `cat /proc/meminfo`                                                                                      |
| [Time](https://starship.rs/config/#time)                 | `date`                                                                                                   |
| [Username](https://starship.rs/config/#username)         | `whoami`, `printf "$USER"`                                                                               |

> _Displaying battery level in shell script can be enhanced with [`battery-level-cli`](https://github.com/gillstrom/battery-level-cli)._

## 🔶 Git informations

| Module                                                 | Shell script                                                                                                                  |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| [Git Branch](https://starship.rs/config/#git-branch)   | `git rev-parse --abbrev-ref HEAD`                                                                                             |
| [Git Commit](https://starship.rs/config/#git-commit)   | `git rev-parse --verify --short HEAD`, `git tag --points-at HEAD`                                                             |
| [Git State](https://starship.rs/config/#git-state)     | _#TODO_                                                                                                                       |
| [Git Metrics](https://starship.rs/config/#git-metrics) | `git diff --shortstat`                                                                                                        |
| [Git Status](https://starship.rs/config/#git-status)   | `git status --porcelain -b 2> /dev/null` [...](https://github.com/starship/starship/discussions/1252#discussioncomment-58920) |

## 🇻 Programs version

> _Check out [asdf](https://asdf-vm.com) for manage multiple runtime versions._

| Module                                                       | Shell script                                                                 |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------- |
|          [CMake](https://starship.rs/config/#cmake)          | `cmake --version \| head -n '1' \| cut -d ' ' -f '3'`                        |
| [COBOL/GNUCOBOL](https://starship.rs/config/#cobol-gnucobol) | `cobc -version \| head -n '1' \| cut -d ' ' -f '3'`                          |
|        [Crystal](https://starship.rs/config/#crystal)        | `crystal version \| head -n '1' \| cut -d ' ' -f '2'`                        |
|           [Dart](https://starship.rs/config/#dart)           | `dart --version 2>&1 \| cut -d ' ' -f '4'`                                   |
|           [Deno](https://starship.rs/config/#deno)           | `deno eval 'console.log(Deno.version.deno)'`                                 |
|         [Elixir](https://starship.rs/config/#elixir)         | `elixir -e 'IO.write System.version'`                                        |
|            [Elm](https://starship.rs/config/#elm)            | `elm --version`                                                              |
|         [Erlang](https://starship.rs/config/#erlang)         | `erl -noshell -eval 'io:format(erlang:system_info(otp_release)), halt().'`   |
|         [Golang](https://starship.rs/config/#golang)         | `go version \| tr -dc ' .[:digit:]' \| cut -d ' ' -f '3'`                    |
|           [Helm](https://starship.rs/config/#helm)           | `helm version '--template={{.Version}}' \| tr -d 'v'`                        |
|           [Java](https://starship.rs/config/#java)           | `java -version 2>&1 \| head -n '1' \| sed -e 's/_.*//; s/.*"//'`             |
|          [Julia](https://starship.rs/config/#julia)          | `julia --eval 'print(VERSION)'`                                              |
|         [Kotlin](https://starship.rs/config/#kotlin)         | `kotlin -version \| sed -e 's/.*n //; s/-.*//'`                              |
|            [Lua](https://starship.rs/config/#lua)            | `lua -e 'io.write(_VERSION:gsub("Lua ", ""))'`                               |
|            [Nim](https://starship.rs/config/#nim)            | `nim --version \| head -n '1' \| cut -d ' ' -f '4'`                          |
|         [NodeJS](https://starship.rs/config/#node-js)        | `node -e 'console.log(process.versions.node)'`                               |
|          [OCaml](https://starship.rs/config/#ocaml)          | `ocaml --version \| cut -d ' ' -f '5'`                                       |
|           [Perl](https://starship.rs/config/#perl)           | `perl -e "printf '%vd', $^V"`                                                |
|            [PHP](https://starship.rs/config/#php)            | `php -r 'print(phpversion());'`                                              |
|         [Pulumi](https://starship.rs/config/#pulumi)         | `pulumi version 2>'/dev/null'`                                               |
|     [PureScript](https://starship.rs/config/#purescript)     | `purs --version`                                                             |
|         [Python](https://starship.rs/config/#python)         | `python -c 'import platform; print(platform.python_version())'`              |
|              [R](https://starship.rs/config/#r)              | `R --version \| head -n '1' \| cut -d ' ' -f '3'`                            |
|            [Red](https://starship.rs/config/#red)            | `red --version`                                                              |
|           [Ruby](https://starship.rs/config/#ruby)           | `ruby -e 'print RUBY_VERSION'`                                               |
|           [Rust](https://starship.rs/config/#rust)           | `rustc --version \| cut -d ' ' -f '2'`                                       |
|          [Scala](https://starship.rs/config/#scala)          | `scala -e 'print(util.Properties.versionNumberString)'`                      |
|          [Swift](https://starship.rs/config/#swift)          | `swift -version \| head -n '1' \| cut -d ' ' -f '3'`                         |
|        [Vagrant](https://starship.rs/config/#vagrant)        | `vagrant --version \| cut -d ' ' -f '2'`                                     |
|          [VLang](https://starship.rs/config/#vlang)          | `v version \| cut -d ' ' -f '2'`                                             |
|            [Zig](https://starship.rs/config/#zig)            | `zig version`                                                                |

## 🎲 Other

| Module                                                                   | Shell script                  |
| ------------------------------------------------------------------------ | ----------------------------- |
| [AWS](https://starship.rs/config/#aws)                                   | _#TODO_                       |
| [Azure](https://starship.rs/config/#azure)                               | _#TODO_                       |
| [Conda](https://starship.rs/config/#conda)                               | `printf "$CONDA_DEFAULT_ENV"` |
| [Docker Context](https://starship.rs/config/#docker-context)             | _#TODO_                       |
| [Dotnet](https://starship.rs/config/#dotnet)                             | _#TODO_                       |
| [Google Cloud (gcloud)](https://starship.rs/config/#google-cloud-gcloud) | _#TODO_                       |
| [Kubernetes](https://starship.rs/config/#kubernetes)                     | _#TODO_                       |
| [Mercurial Branch](https://starship.rs/config/#mercurial-branch)         | _#TODO_                       |
| [Nix-shell](https://starship.rs/config/#nix-shell)                       | _#TODO_                       |
| [OpenStack](https://starship.rs/config/#openstack)                       | _#TODO_                       |
| [Package Version](https://starship.rs/config/#package-version)           | _#TODO_                       |
| [Singularity](https://starship.rs/config/#singularity)                   | _#TODO_                       |
| [Sudo](https://starship.rs/config/#sudo)                                 | _#TODO_                       |
| [Terraform](https://starship.rs/config/#terraform)                       | _#TODO_                       |
| [VCSH](https://starship.rs/config/#vcsh)                                 | _#TODO_                       |