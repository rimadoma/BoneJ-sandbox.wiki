# Coding guidelines for BoneJ Ops and utility classes

## General
1. Follow [ImageJ](http://imagej.net/Coding_style) coding style
2. Follow the guidelines outlined in [this article](http://blog.joda.org/2015/08/java-se-8-optional-pragmatic-approach.html)
3. Implement the idea of preconditions with the [Preconditions](https://github.com/google/guava/wiki/PreconditionsExplained) class from Guava,
   i.e. throw exceptions if the arguments of your public methods are invalid.
4. If your ```public``` or ```protected``` method of type ```T``` can return a null,
   change its signature to ```Optional<T>```, and return ```Optional.empty()``` instead
5. Strive to write readable code by naming methods and members sensibly, using constants instead magic numbers, chopping large methods into smaller ones etc.
6. Make parameters and local variables ```final``` when possible

## Documentation
1. Write comments in [Javadoc](http://www.oracle.com/technetwork/articles/java/index-137868.html) syntax
2. Document your class
3. Document at least the ```public``` methods of your class if not self-explanatory,
   i.e. ```getLength() { return length; }```
4. State ```throws``` in your method signature if it throws exceptions
5. Use @Nullable annotation from ```javax.annotation.Nullable``` when method parameters can be left null
6. Mark regions with ```//region``` ... ```//endregion```. They are handy in IntelliJ.
7. Explicitly declare the types of your ```@Parameters```
8. Declare ```@Parameters``` in the following order: ```ItemIO.INPUT```, ```ItemIO.BOTH```, ```ItemIO.OUTPUT```, services

