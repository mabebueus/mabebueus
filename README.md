![](Assets/logo.png)

# ArcticTraining

A tool aimed to increase Swift code quality, by checking for conformance to code metrics.

[![Build Status](https://travis-ci.org/yopeso/auroraserver.svg?branch=master)](https://travis-ci.org/yopeso/auroraserver)
[![codecov.io](https://codecov.io/github/yopeso/auroraserver/coverage.svg?branch=master)](https://codecov.io/github/yopeso/auroraserver?branch=master)
[![Release version](https://img.shields.io/badge/release-0.2.2-blue.svg)](https://github.com/yopeso/auroraserver/releases/tag/0.2.2)
[![Swift Code](https://img.shields.io/badge/language-swift-orange.svg)](https://github.com/yopeso/auroraserver)
[![Platform](https://img.shields.io/badge/platform-osx-yellow.svg)](https://github.com/yopeso/auroraserver)
[![License](https://img.shields.io/badge/license-MIT-lightgrey.svg)](https://github.com/yopeso/auroraserver/blob/master/LICENSE)

auroraserver uses [SourceKitten](https://github.com/S2dentik/SourceKitten) to a more
accurate [AST](http://clang.llvm.org/docs/IntroductionToTheClangAST.html)
representation and generates the final report in either **Xcode, JSON, PMD** or **plain text** formats.

## Installation

### Homebrew (recommended)
You need to have [Homebrew](http://brew.sh) installed.
```shell
brew update
brew install auroraserver
```
### Source
Rebuild dependencies by running `carthage bootstrap --platform Mac` ([Carthage](https://github.com/Carthage/Carthage) required)  
Clone the project and run `make install` (**latest version of Xcode required**).

### Package
Download the latest [release](https://github.com/yopeso/auroraserver/releases) and run:
```shell
auroraserver.app/Contents/Resources/install
```

## Usage

### Xcode

To get warnings displayed in the IDE add a new **Run Script Phase** with:

```bash
if which auroraserver >/dev/null; then
  auroraserver -p ${PROJECT_DIR} -r xcode
else
  echo "auroraserver not installed"
fi
```
![](Assets/runscriptphase.png)

### Command line 

To use auroraserver from command line run it as follows:

`auroraserver [option1 [option1_argument]] [option2 option2_argument] […]`

##### Available options

|`auroraserver`           |Description|
|----------------|-------------------|
|`-h`/`--help`| Print **help**.|
|`-v`/`--version`| Print auroraserver **version**.|
|`-p`/`--path` `path`| **Path** to the folder to be analysed (current folder by default).|
|`-e`/`--exclude` `file`| Path to either **directory or file to be excluded** from analysis.|
|`-ef`/`--excludeFile` `file`| Path to **exclude file** in `.yml` format.|
|`-f`/`--file` `file`| File to be **included** in analysis (may be from an external source).|
|`-t`/`--type` `type`| **Type of files** to be analysed.|
|`-vl`/`--verbosityLevel` `level`| **Verbosity level** for output messages (info, warning and error).|
|`-r`/`--reporter` `type:name`| Type of final report (**json, xcode, pmd** or **plain text**) and filename.|
|`-rc`/`--ruleCustomization` `rule=value`| **Customize rules** by giving custom values. See [help](/Resources/Help.txt) for more details.|

`auroraserver` alone with **no arguments** analyses `.swift` files inside current folder.


### Excludes

If you want to exclude some files or folders from checking create a new `.yml` file and call auroraserver with
`-ef /path/to/file` argument.  
Default filename is `excludes.yml` and its default location is the folder
specified by `--path` flag.  
The following excluding name formats can be specified:

```yaml
- "/path/to/file"
- "file"
- "Folder"
- "Folder/*"
- ".*Tests.*"
```


### Rules

These are the code quality rules currently existing:

#### Excessive Class Length

[Number of lines in a class]("http://phpmd.org/rules/codesize.html#excessiveclasslength") must not exceed given limit. Default limit = `400 lines`.  
Example: `auroraserver -rc ExcessiveClassLength=100`.

#### Excessive Method Length

[Number of lines in a method]("http://phpmd.org/rules/codesize.html#excessivemethodlength") must not exceed given limit. Default limit = `20 lines`.  
Example: `auroraserver -rc ExcessiveMethodLength=10`.

#### Too Many Methods

[Number of methods in a class]("http://phpmd.org/rules/codesize.html#toomanymethods") must not exceed given limit. Default limit = `10 methods`.  
Example: `auroraserver -rc TooManyMethods=7`.

#### Cyclomatic Complexity

[Cyclomatic Complexity](http://phpmd.org/rules/codesize.html#cyclomaticcomplexity) number of a method must not exceed maximal admitted value. Default = `5`.  
Example: `auroraserver -rc CyclomaticComplexity=10`.

#### Nested Block Depth

[Block Depth](http://docs.oclint.org/en/dev/rules/size.html#nestedblockdepth) of a method must not exceed maximal admitted value. Default = `3`.  
Example: `auroraserver -rc NestedBlockDepth=7`.

#### N-Path Complexity

[N-Path Complexity](http://phpmd.org/rules/codesize.html#npathcomplexity) of a method must not exceed maximal admitted value. Default = `100`.  
Example: `auroraserver -rc NPathComplexity=50`.

#### Excessive Parameter List

[Number of parameters](http://phpmd.org/rules/codesize.html#excessiveparameterlist) given to a method must not exceed maximal admitted value. Default = `3`.  
Example: `auroraserver -rc ExcessiveParameterList=5`.

## Credits

Thanks to [JP Simard](https://github.com/jpsim) for developing [SourceKitten](https://github.com/jpsim/SourceKitten).

## License

MIT Licensed.
