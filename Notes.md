### How to Install Maven on Mac

1. Maven Built-In
To verify the Maven installation, in terminal, issue the command mvn -version.

$mvn -version

1.1 – Where is Maven installed?
A quick check with whereis command :

$ whereis mvn
/usr/bin/mvn

$ cd /usr/bin
$$ ls -ls | grep mvn
8 lrwxr-xr-x 1 root wheel 24 May 23 15:57 mvn -> /usr/share/maven/bin/mvn

2.1 – Download Maven
Download the Maven, for example apache-maven-3.1.1-bin.tar.gz. Extracts it,

tar -xvf apache-maven-3.1.1-bin.tar.gz

$pwd
/Users/yourusername/apache-maven-3.1.1

2.2 – Set Maven command in environment variable.

Update ~/. bash_profile – create this file if doesn’t exist.

$ vim ~/.bash_profile

~/.bash_profile
export M2_HOME=/Users/yourusername/apache-maven-3.1.1
export PATH=$PATH:$M2_HOME/bin

Restart the terminal. Test it.
$mvn -version

### How to run your app on a specific port, do:
java -jar myWebApp.jar --server.port=8085

### How to JavaScript:
- There are 6 primitive types in javaScript: Undefined, NULL, BOOLEAN, NUMBER, String and Symbol(used in ES6)
  - javaScript follow dymanic types not a static like other language
- var person = new Object();    is the same as     var person = {};
- global execution context in java are like main in java. Local variables overwrite global ones
- JavaScript execute action or function in the order they happen.
- In general use === or !== (instead of == and != ) to compare primitives  
  - Ref: [Equality_comparisons](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)
- In JS functions are objects 
- In JS primitive are assigned by value ( each variable hold its own copy) - Objects by reference ( each var points to the same object.
- this key word in JS always represent the outer object (not the necessarily the inner in which it resides)
use "var self = this" inside of local functions/objects and use self in the rest of the code to make sure you are still pointing to the global "this"
- JS array can hold anything, functions, numbers, strings,... because of its dynamics typing capability.
- There is no function overloading in JS like you to in Java (you can't use the same name with different number of arguments)
- IIFE (function(){consol.log("Hi") }());
  -How to affect a global object from an IIFE (see Bookmark)
- Closure