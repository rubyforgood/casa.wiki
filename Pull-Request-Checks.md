> _Last reviewed: 2023-07-02_

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [brakeman](#brakeman)
- [codeclimate](#codeclimate)
- [CodeQL](#codeql)
- [docker](#docker)
- [ERB lint](#erb-lint)
- [factory bot lint](#factory-bot-lint)
- [filetype labeler](#filetype-labeler)
- [rspec](#rspec)
- [spec checker](#spec-checker)
- [standardrb](#standardrb)
- [Yaml Lint](#yaml-lint)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Besides codeclimate, all configuration for these checks are located in [`.github/workflows/`](https://github.com/rubyforgood/casa/tree/main/.github/workflows)  

### brakeman  
&ensp;&ensp;Checks for rails vulnerabilities  

### codeclimate  
&ensp;&ensp;Checks code for maintainability.  
&ensp;&ensp;Treat this check like warnings.  

### CodeQL
&ensp;&ensp;Checks for vulnerabilities in code  

### docker
&ensp;&ensp;Checks if all the tests pass in the docker environment  

### ERB lint
&ensp;&ensp;Checks if `.erb` files are linted
  
### factory bot lint
&ensp;&ensp;Checks if the [factories](https://github.com/thoughtbot/factory_bot/blob/master/GETTING_STARTED.md#defining-factories) are valid  

### filetype labeler  
&ensp;&ensp;Labels the pull request based on what files were changed  

### rspec
&ensp;&ensp;Checks if the vast majority of tests pass  

### spec checker  
&ensp;&ensp;Checks if each ruby file in `app/` has a corresponding test file in `spec/`.  
&ensp;&ensp;Files in `app/controllers/` should be tested with a `spec/request` test

### standardrb
&ensp;&ensp;Checks if ruby files are linted

### Yaml Lint
&ensp;&ensp;Checks if `.yml` files are linted