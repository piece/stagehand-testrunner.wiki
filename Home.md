## Stagehand_TestRunner - A continuous test runner for CLI

[![Total Downloads](https://poser.pugx.org/piece/stagehand-testrunner/downloads.png)](https://packagist.org/packages/piece/stagehand-testrunner)
[![Latest Stable Version](https://poser.pugx.org/piece/stagehand-testrunner/v/stable.png)](https://packagist.org/packages/piece/stagehand-testrunner)
[![Latest Unstable Version](https://poser.pugx.org/piece/stagehand-testrunner/v/unstable.png)](https://packagist.org/packages/piece/stagehand-testrunner)

Stagehand_TestRunner is a continuous test runner to run unit tests in CLI.

It makes unit testing in a local environment much easier and comfortable. Additionally it can easily be integrated with a continuous integration server like [Jenkins](http://jenkins-ci.org/). It has been designed for integration into Integrated Development Environments (IDEs), a developer can create an extension like [MakeGood](http://piece-framework.com/projects/makegood).

![Continuous Testing and Notification](https://github.com/piece/stagehand-testrunner/wiki/images/continuous_testing_and_notification_800.png)

### Features

* Runs tests when a file is saved. (**Continuous Testing**)
* Runs tests in the specified directory.
* Runs tests in the specified file.
* Runs only the specified tests in the specified file.
* Runs only the tests in the specified classes.
* Colors the output.
* Preloads the specified PHP script before running tests.
* Notifies test results.
* Logs test results into the specified file in the [JUnit](http://www.junit.org/) XML format.
* Prints detailed progress report.
* Stops on the first failure or error.
* Specifies the test file pattern.
* Uses a YAML-based configuration file.
* Runs the phpunit command via the testrunner command.
* Supports [PHPUnit](https://github.com/sebastianbergmann/phpunit).

### Requirements

* PHP 5.3.3 or greater
* [pcre](http://www.php.net/manual/en/book.pcre.php)
* [SPL](http://www.php.net/manual/en/book.spl.php)
* [dom](http://www.php.net/manual/en/book.dom.php)
* [mbstring](http://www.php.net/manual/en/book.mbstring.php)
* [Symfony ClassLoader](http://symfony.com/doc/current/components/class_loader.html) 2.0.0 or greater
* [Symfony Config](http://symfony.com/doc/current/components/config/index.html) 2.0.0 or greater
* [Symfony Console](http://symfony.com/doc/current/components/console.html) 2.0.0 or greater
* [Symfony DependencyInjection](http://symfony.com/doc/current/components/dependency_injection.html) 2.0.0 or greater
* [Symfony Finder](http://symfony.com/doc/current/components/finder.html) 2.0.0 or greater
* [Symfony Process](http://symfony.com/doc/current/components/process.html) 2.0.0 or greater
* [Stagehand_AlterationMonitor](http://piece-framework.com/projects/show/stagehand-alterationmonitor) 2.0.1 or greater
* [Stagehand_ComponentFactory](http://piece-framework.com/projects/show/stagehand-componentfactory) 1.0.0 or greater
* [Symfony Yaml](http://symfony.com/doc/current/components/yaml.html) 2.0.0 or greater
* (optional) [PHPUnit](http://phpunit.de/) 3.7.0 or greater
* (optional) [Growl for Windows](http://www.growlforwindows.com/gfw/) (Windows), [Growl](http://growl.info/) (Mac OS X), the **libnotify-bin** package (in Ubuntu)

### Installation

| **Package** | **Version** | **Stability** | **Release Date** | **License** | |
|-------------------|-----------|--------|------------|-------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **Stagehand_TestRunner** | **4.0.0** | stable | 2014-06-06 | [The BSD 2-Clause License](http://opensource.org/licenses/BSD-2-Clause) | [Release Notes](https://github.com/piece/stagehand-testrunner/releases/tag/v4.0.0) |
| Stagehand_TestRunner | 3.6.2 | stable | 2013-11-01 | [The BSD 2-Clause License](http://opensource.org/licenses/BSD-2-Clause) | [Release Notes](https://github.com/piece/stagehand-testrunner/releases/tag/v3.6.2) |

Stagehand_TestRunner can be installed using [Composer](http://getcomposer.org/).

First, add the dependency to **piece/stagehand-testrunner** into your **composer.json** file as the following:

```json
{
    "require-dev": {
        "piece/stagehand-testrunner": "~4.0"
    }
}
```

Second, update your dependencies as the following:

```console
composer update piece/stagehand-testrunner
```

Finally, compile Stagehand_TestRunner for your environment as the following:

```console
vendor/bin/testrunner compile
```

### Documentation

* [Release Notes](https://github.com/piece/stagehand-testrunner/releases)

### Source

#### Browse Source Code

[Browse Source Code](https://github.com/piece/stagehand-testrunner)

#### Git Access

```console
git clone https://github.com/piece/stagehand-testrunner.git
```

### Support

If you find a bug or have a question, or want to request a feature, create an issue or pull request for it on [Issues](https://github.com/piece/stagehand-testrunner/issues).

### Copyright

Copyright (c) 2005-2014 KUBO Atsuhiro and [contributors](https://github.com/piece/stagehand-testrunner/wiki/Contributors), All rights reserved.

### License

[The BSD 2-Clause License](http://opensource.org/licenses/BSD-2-Clause)
