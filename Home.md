> *Base on [Starship v1.0.0 (2021-11-09)](https://github.com/starship/starship/releases/tag/v1.0.0).*

## Basic

| Module                                                                   | Shell script              |
| ------------------------------------------------------------------------ | ------------------------- |
| [Custom commands](https://starship.rs/config/#custom-commands)           | _Custom commands_         |
| [Directory](https://starship.rs/config/#directory)                       | `printf "$PWD"`           |
| [Environment Variable](https://starship.rs/config/#environment-variable) | `printf "$some_variable"` |
| [Line Break](https://starship.rs/config/#line-break)                     | `printf "\n"`             |
| [Prompt](https://starship.rs/config/#prompt)                             | `printf "somestring"`     |
| [SHLVL](https://starship.rs/config/#shlvl)                               | `printf "$SHLVL"`         |

> *Displaying current directory in shell script can be enhanced with [`path_prettier`](https://github.com/NNBnh/path_prettier).*

## Shell feature

DIYship:

| Module                                                           | Environment variable                     |
| ---------------------------------------------------------------- | ---------------------------------------- |
| [Character](https://starship.rs/config/#character)               | `$DIYSHIP_STATUS` and `$DIYSHIP_KEYMAP`  |
| [Command Duration](https://starship.rs/config/#command-duration) | `$DIYSHIP_DURATION`                      |
| [Jobs](https://starship.rs/config/#jobs)                         | `$DIYSHIP_JOBS`                          |
| [Shell](https://starship.rs/config/#shell)                       | `$DIYSHIP_SHELL`                         |
| [Status](https://starship.rs/config/#status)                     | `$DIYSHIP_STATUS`, `$DIYSHIP_PIPESTATUS` |

> *Displaying command duration in shell script can be enhanced with [`ms2duration`](https://github.com/info-mono/ms2duration).*

> *Displaying status in shell script can be enhanced with [`status2signal`](https://github.com/info-mono/status2signal).*

## System

| Module                                                   | Shell script                                                                                             |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [Battery](https://starship.rs/config/#battery)           | `cat /sys/class/power_supply/BAT1/capacity`, `cat /sys/class/power_supply/BAT1/status` (sometime `BAT0`) |
| [Hostname](https://starship.rs/config/#hostname)         | `hostname`                                                                                               |
| [Memory Usage](https://starship.rs/config/#memory-usage) | `cat /proc/meminfo`                                                                                      |
| [Time](https://starship.rs/config/#time)                 | `date`                                                                                                   |
| [Username](https://starship.rs/config/#username)         | `whoami`, `printf "$USER"`                                                                               |

## Git

| Module                                                 | Shell script                                                      |
| ------------------------------------------------------ | ----------------------------------------------------------------- |
| [Git Branch](https://starship.rs/config/#git-branch)   | `git rev-parse --abbrev-ref HEAD`                                 |
| [Git Commit](https://starship.rs/config/#git-commit)   | `git rev-parse --verify --short HEAD`, `git tag --points-at HEAD` |
| [Git State](https://starship.rs/config/#git-state)     | `#TODO`                                                           |
| [Git Metrics](https://starship.rs/config/#git-metrics) | `git diff --shortstat`                                            |
| [Git Status](https://starship.rs/config/#git-status)   | `#TODO`                                                           |

- https://github.com/starship/starship/discussions/1252#discussioncomment-58920
- https://github.com/romkatv/powerlevel10k#what-do-different-symbols-in-git-status-mean
- https://github.com/NNBnh/dots/blob/9f8139add78b159552b0ef3bab9b3e8aceaf62d6/home/.config/starship.toml#L78-L89

## Version

| Module                                                       | Shell script                                                                 |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------- |
|          [CMake](https://starship.rs/config/#cmake)          | `cmake --version \| head -n '1' \| cut -d ' ' -f '3'`                        |
| [COBOL/GNUCOBOL](https://starship.rs/config/#cobol-gnucobol) | `#TODO`                                                                      |
|        [Crystal](https://starship.rs/config/#crystal)        | `crystal version \| head -n '1' \| cut -d ' ' -f '2'`                        |
|           [Dart](https://starship.rs/config/#dart)           | `#TODO`                                                                      |
|           [Deno](https://starship.rs/config/#deno)           | `#TODO`                                                                      |
|         [Elixir](https://starship.rs/config/#elixir)         | `#TODO`                                                                      |
|            [Elm](https://starship.rs/config/#elm)            | `#TODO`                                                                      |
|         [Erlang](https://starship.rs/config/#erlang)         | `#TODO`                                                                      |
|         [Golang](https://starship.rs/config/#golang)         | `go version \| tr -dc ' .[:digit:]' \| cut -d ' ' -f '3'`                    |
|           [Helm](https://starship.rs/config/#helm)           | `#TODO`                                                                      |
|           [Java](https://starship.rs/config/#java)           | `java -version 2>&1 \| head -n '1' \| cut -d '"' -f '2' \| sed -e 's/_.*//'` |
|          [Julia](https://starship.rs/config/#julia)          | `#TODO`                                                                      |
|         [Kotlin](https://starship.rs/config/#kotlin)         | `#TODO`                                                                      |
|            [Lua](https://starship.rs/config/#lua)            | `#TODO`                                                                      |
|            [Nim](https://starship.rs/config/#nim)            | `#TODO`                                                                      |
|         [NodeJS](https://starship.rs/config/#node-js)        | `#TODO`                                                                      |
|          [OCaml](https://starship.rs/config/#ocaml)          | `#TODO`                                                                      |
|           [Perl](https://starship.rs/config/#perl)           | `perl -e "printf '%vd', $^V"`                                                |
|            [PHP](https://starship.rs/config/#php)            | `#TODO`                                                                      |
|         [Pulumi](https://starship.rs/config/#pulumi)         | `#TODO`                                                                      |
|     [PureScript](https://starship.rs/config/#purescript)     | `#TODO`                                                                      |
|         [Python](https://starship.rs/config/#python)         | `python -c 'import platform; print(platform.python_version())'`              |
|              [R](https://starship.rs/config/#r)              | `#TODO`                                                                      |
|            [Red](https://starship.rs/config/#red)            | `#TODO`                                                                      |
|           [Ruby](https://starship.rs/config/#ruby)           | `ruby -e 'print RUBY_VERSION'`                                               |
|           [Rust](https://starship.rs/config/#rust)           | `#TODO`                                                                      |
|          [Scala](https://starship.rs/config/#scala)          | `#TODO`                                                                      |
|          [Swift](https://starship.rs/config/#swift)          | `#TODO`                                                                      |
|        [Vagrant](https://starship.rs/config/#vagrant)        | `#TODO`                                                                      |
|          [VLang](https://starship.rs/config/#vlang)          | `#TODO`                                                                      |
|            [Zig](https://starship.rs/config/#zig)            | `#TODO`                                                                      |

## Other

| Module                                                                   | Shell script                  |
| ------------------------------------------------------------------------ | ----------------------------- |
| [AWS](https://starship.rs/config/#aws)                                   | `#TODO`                       |
| [Conda](https://starship.rs/config/#conda)                               | `printf "$CONDA_DEFAULT_ENV"` |
| [Docker Context](https://starship.rs/config/#docker-context)             | `#TODO`                       |
| [Dotnet](https://starship.rs/config/#dotnet)                             | `#TODO`                       |
| [Google Cloud (gcloud)](https://starship.rs/config/#google-cloud-gcloud) | `#TODO`                       |
| [Kubernetes](https://starship.rs/config/#kubernetes)                     | `#TODO`                       |
| [Mercurial Branch](https://starship.rs/config/#mercurial-branch)         | `#TODO`                       |
| [Nix-shell](https://starship.rs/config/#nix-shell)                       | `#TODO`                       |
| [OpenStack](https://starship.rs/config/#openstack)                       | `#TODO`                       |
| [Package Version](https://starship.rs/config/#package-version)           | `#TODO`                       |
| [Singularity](https://starship.rs/config/#singularity)                   | `#TODO`                       |
| [Terraform](https://starship.rs/config/#terraform)                       | `#TODO`                       |
| [VCSH](https://starship.rs/config/#vcsh)                                 | `#TODO`                       |