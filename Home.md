
Brahma-Dao is an annotation processor which generates dao classes with basic functionalities for entity classes with ```@GenerateDao``` annotation. The basic idea is to destroy the boiler plate of a project by generating it using annotation processing.

## Annotation Processing
Annotation processing is a tool build in javac for scanning and processing annotations at compile time.You can register your own annotation processor for certain annotations.For more information on annotation processing you can check this [blog](http://hannesdorfmann.com/annotation-processing/annotationprocessing101).

## External Libraries
* [Java Poet ](https://github.com/square/javapoet) Code generation library.
* [Google Auto Service](https://github.com/google/auto/tree/master/service) Register annotation processor library.
* [Compile Testing](https://github.com/google/compile-testing) Annotation Processor testing library.
* [Dropwizard-Hibernate](https://www.dropwizard.io/0.7.1/docs/manual/hibernate.html) Provides annotations for validations.