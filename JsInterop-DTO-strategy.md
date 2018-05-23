This strategy is used to specify JSON schemes using Java to transfer objects in REST services. It is here because this is the preferred strategy to use with AutoREST and it consist on limiting the Java language features to the common denominator between the client side (GWT Java and JavaScrip JSON) and the server side (Java and some JSON codec library like Jackson or Gson).
![image](https://user-images.githubusercontent.com/1042225/40441171-84db5032-5ec0-11e8-948e-434eaf661607.png)

A basic example of the [nominatim](https://github.com/ibaca/autorest-nominatim-example) REST service model defined using this strategy:
```
@JsType(isNative = true, namespace = JsPackage.GLOBAL, name = "Object") class SearchResult {
    public String display_name; //ex: "Málaga, Provincia de Málaga, Andalusia, Spain"
    public String lat, lon; //ex: lat: "36.7210805", lon: "-4.4210409"
    public double importance; //ex: 0.73359836669253
}
```
The type `SearchResult` is what we call a **DTO**. And this DTO can be serialized or deserialized in the server using default confinguration of almost any JSON encodign library (tested on Jackson and Gson) and also can be serialized or deserialized in the client side using just native JSON.stringify and JSON.parse and it will work in GWT. This is the whole point, we want to define our REST models using Java, and we want to be able to use this common model in both sides. 

The `@JsType` annotation might be a bit scary, but it just mean, in the GWT context, that this type is just a plain JavaScript Object and not an actual java class. So now on, we are going to use `@DTO` instead, sadly, this cannot be use in your actual source code (need to use the long `JsType(native,Object)` annotation), but for the rest of the document `@DTO` is much more descriptive.

The DTO strategy has the big advantage of being super-lightweight in the client side. This strategy do not generate code, it doesn't increment compilation times, and it uses the natively parsed JSON response. Almost all other strategies force you to create a paralel tree of instances, and it copies all values from the parsed JSON to the final "pure java" structure. Those strategies have other advantages, and... actually, this DTO strategy is all about limitations. So if eventually this limitations don't fit your needs, you will get forced to use those other strategies like [gwt-jackson](https://github.com/nmorel/gwt-jackson).

Dealing with DTOs is easy! You only need to follow a few rules detailed here with examples. 

### Compatible types 🔢 

For your DTOs you will need some fields to play with, but you can only use this compatible types:

* Primitive types (❓byte, short, int, ❌long, float, double, boolean, ❓chart)  
* _String_
* Boxed types (Boolean, Double)
* Arrays of compatible types

Remember: **you can not initialize fields, primitive fields do not have default values and you can not write constructors**. Then how would you give default values or avoid the fearsome _null_? So **ALWAYS** use factories:

```java
@JsType(namespace = GLOBAL, name = "Object", isNative = true) class Dto {
    public int intField; // this primitive integer might be null on the client side!
    public String strField; // this is already null in java, so it not a surprise
    
    public static @JsOverlay Dto create(int intField, String strField) {
        Dto out = new Dto();
        out.intField = intField; // but this factory assert is never null!
        out.strField = strField; // but you can assert not-null values using factories too
        return out;
    }
}
```

### With Classes 🗳 

Declaring a Class as DTO will require this additional line:

```java
 @JsType(namespace = GLOBAL, name = "Object", isNative = true)
 class FirstClass { ... }
```

### Getting and accesing data 📚 

If you are using an interface that is transitioning to DTO and you need to access to fields, you will change from:

```java
interface FirstInterface {
    @Nullable String getField();
    void setField(@Nullable String theField);
}
```

to...

```java
class NewClass {
    public @Nullable String theField;
}
```

### Operating with lists 📝 

Accessing your list is simple as:

```java
public Type[] typeList;
public final @JsOverlay @JsonIgnore List<Type> getTypeList() { return Arrays.asList(typeList); }
```

In case you are dealing with _@Nullable_ arrays, no worries! Here's the solution:

```java
// The functions that will make possible the transition between arrays and lists:

public static <T> List<T> optToList(@Nullable T[] data) {
    return data == null ? emptyList() : Arrays.asList(data); }
public static <T> T[] optToArray(List<T> list, IntFunction<T[]> generator) {
    return list.toArray(generator.apply(0)); 
}

//Back to our DTO:

public @Nullable Type[] typeItems;
public final @JsOverlay @JsonIgnore List<Type> getItemList() { return optToList(typeItems); }
public final @JsOverlay @JsonIgnore void setItemList(List<Type> list) {
            this.typeItems = optToArray(list, Type[]::new);
}

````
### Dealing with enums 🏷 

You will read and write _enums_ through _String_ fields:

```java
public String type;
public final @JsOverlay @JsonIgnore TypeEnum getTypeEnum() { return TypeEnum.valueOf(type); }
public final @JsOverlay @JsonIgnore void setTypeEnum(AnEnum.Type type) { this.type = type.name(); }
```