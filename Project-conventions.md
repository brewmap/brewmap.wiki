### Project
* we are using [Issues section](https://github.com/brewmap/brewmap/issues) as primary task management system;
* the main branch of project is `develop` and it's restricted from pushing anything directly;
* the only way to contribute is to create new branches for already proposed issues; every branch should follow naming convention with issue number and short description (eg. for issue [#26 Codify conventions](https://github.com/brewmap/brewmap/issues/26) it should be `#26-codify-conventions`);
* pull requests should be linked to issues by adding "This should close #x" in PR description;
* pull requests should be reviewed by at least one other developer;
* pull requests should be passing all automated checks;

***

### PHP
* we are developing with [PSR-12: Extended Coding Style](https://www.php-fig.org/psr/psr-12/) conventions;
* we are using double quotes for strings;
* we are using strict types mode in every PHP file by adding proper declaration in third line of file;
* we are using typed properties, method parameters type hinting and return types wherever possible;
* we are importing every class in every file (no `\Carbon\Carbon` for example);

***

### Laravel
* we are not using Laravel facades; with [facade class reference](https://laravel.com/docs/master/facades#facade-class-reference) it should be easy to replace every facade with proper dependency injection;
* we are using `query()` static method for all Eloquent queries (`User::query()->where("name", $name)->get()` instead of `User::where("name", $name)->get()`) for readability;
* we are using camelCased attributes in Eloquent models (trait `Brewmap\Eloquent\Traits\CamelCaseAttributes` is taking care of it);

***

### Automation
* to ensure everything is okay, you should run certain scripts before every commit:
* `composer ecs` to execute `ecs check` which is checking almost every code convention with PHP_CodeSniffer and PHP-CS-Fixer underneath;
* `composer psalm` to execute `psalm` which is running static code analysis;1