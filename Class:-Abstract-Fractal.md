# Class: Abstract Fractal
The AbstractFractal class is essentially the core of the program. In this class, you'll have to define the behaviour of the fractal, it's settings and how to render it to the screen. It comes with a couple of predefined methods and variables. These, however, can be overwritten at will. 

## Variables

``` java
protected String name;
```
This variable depicts the name of the fractal. For good practice, the name should be fairly descriptive, e.g.: "Julia Fractal".  
**Note**: This name should be unique since it is used to store and select fractals in the ```FractalManager```.

``` java
protected Scale scale;
```
The scale provides a easy interface for a mathematical projection to the screen. It comes packed with a ton of useful methods. 

``` java
protected ColorSchemeManager colorSchemeManager;
```
Every fractal has it's own colour scheme manager. This manager stores all possible schemes that this fractal can use. It should be noted that this manager should be initialised when creating the fractal and filled with colour schemes. 

## Methods
```java
public String getName() {
public Scale getScale() {
public void setScale(Scale scale) {
public ColorSchemeManager getColorSchemeManager() {
```
The above methods are self explanatory. Note that only the ```scale```has a setter. The name should not be altered while the program is running and the colour scheme manager can be modified using it's own methods. 

```java
public void requestImage(ThreadFactory threadFactory, int imageWidth, int imageHeight);
```
This method is used in the ```FractalManager``` to generate the threads that will draw the fractal. It passes the needed information about the fractal to the thread factory. 

```java
public abstract BufferedImage generateImage(int imagewidth, int imageHeight, Scale scale);
```


```java
public void loadDefaultSettings();
```