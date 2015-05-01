See also [[DevOps]]

## Vagrant 
[Vagrant](http://www.vagrantup.com/) is a tool, lets you run each project in its own dedicated virtual environment.

Vagrant provides a command-line interface which allows you to define, control containers/virtual machines that represent a _repeatable_ built and configured application 

With Vagrant:
* The development environment config can accurately mimic the production environment.
* Integrated provisioning tools such as [[Puppet]] and [[Chef]] allow you to store conguration in a standard format, which can also be used to update production environments.
* Each project is separate in its own virtualized environment, so issues as a result of conguration and version differences for dependencies on different projects are things of the past.
*  New team members can be onboarded to new projects as easy as
```
git clone && vagrant up.
```
* The headache of linking code that you write on your own machine to your
virtualized development environment, is taken care of either through
custom-synced folders or the default-synced folder (everything in your project's folder gets mapped to Vagrant).
* The environment can act as if it was your local machine and can map the web server port (80) of your development machine to your development environment if you wish.
* You can let colleagues view your own development environment, as well as easily share the development environment.


## Links and Reference 

* [Vagrant Home](https://www.vagrantup.com/)