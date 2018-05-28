This strategy is used to specify JSON models compatibles with Java servers and GWT clients. It consists on limiting the Java language features to the common denominator between the client side (GWT Java and Javascript JSON) and the server side (Java and some JSON codec library like Jackson or Gson).
![image](https://user-images.githubusercontent.com/1042225/40441171-84db5032-5ec0-11e8-948e-434eaf661607.png)

A basic example of the [nominatim](https://github.com/ibaca/autorest-nominatim-example) REST service model defined using this strategy:
```
@JsType(isNative = true, namespace = JsPackage.GLOBAL, name = "Object") class SearchResult {
    public String display_name; //ex: "Málaga, Provincia de Málaga, Andalusia, Spain"
    public String lat, lon; //ex: lat: "36.7210805", lon: "-4.4210409"
    public double importance; //ex: 0.73359836669253
}
```
The type `SearchResult` is what we call a **DTO**. And this DTO can be serialized or deserialized in the server using default configuration of almost any JSON encoding library (tested on Jackson and Gson) and also can be serialized or deserialized in the client side using just native `JSON.stringify` and `JSON.parse` and it will work in GWT. This is the whole point, we want to define our REST models using Java, and we want to be able to use this common model on both sides. 

The `@JsType` annotation might be a bit scary, but it just means, in the GWT context, that this type is a plain Javascript Object and not an actual java class, and it is this _"is not an actual java class"_ what will make it so **limited**.

On the other hand, the DTO strategy has the big advantage of being super-lightweight on the client side. This strategy does not generate code, it doesn't increment compilation times, and it uses the natively parsed JSON response. Almost all other strategies force you to create a parallel tree of instances, and it copies all values from the parsed JSON to the final "pure java" structure. Those strategies have other advantages, and... actually, this DTO strategy is all about limitations. So if eventually, these limitations don't fit your needs, you will get forced to use those other strategies like [gwt-jackson](https://github.com/nmorel/gwt-jackson).

Dealing with DTOs is easy! You only need to follow a few rules detailed here with examples. 

### Compatible types 🔢

DTOs are classes annotated with `@JsType(namespace = GLOBAL, name = "Object", isNative = true)` and all its fields are of any of these types **compatible types**:
* **Primitive types** (only byte, short, int, ~~long~~, float, double, boolean, chart)  
* **Boxed types** (only Boolean, Double)
* **String**
* **Arrays of** a compatible type
* **DTOs** (yep, this is recursive!)

DTOs limitations (bc in the client side DTO instances are `Objects` instantiated by the JSON.parse function):
* primitive fields do not have default values (this also means primitive field might be null on the client side!)
* cannot have initializers (so the primitive nullability cannot be solved using default values)
* cannot have constructors 

Then how would you give default values or avoid the fearsome _null_? **ALWAYS** use factories:
```java
@JsType(namespace = GLOBAL, name = "Object", isNative = true) class Dto {
    public int intField; // this primitive integer might be null on the client side!
    public String strField; // this is already null in java, so it isn't a surprise
    
    public static @JsOverlay Dto create(int intField, String strField) {
        Dto out = new Dto();
        out.intField = intField; // this factory assert 'intField' is never null!
        out.strField = strField; // or any other '@Nonnull' field
        return out;
    }
}
```
Factories are a good idea anyways. So just be clean and always instantiate DTOs using a factory. If the instance has primitives always initialize them in the factory.

### Getters and setters 📚 

As you can see in previous examples, getter and setter aren't used. We strongly discourage using it. DTOs MUST not have any behavior, only data. Getters and setter add no value, no clarity. So, **always** declare fields as fields, no getters and setters.

BUT! sometimes it is useful to add some java friendly transform utility. This method will not describe the content of the DTO, it just adds some nice transformation. Those methods are called "extension methods" (bc there are actually poor man's extension methods) and can be defined this way:

```java
@JsType(namespace = GLOBAL, name = "Object", isNative = true) class Dto {
    public String msg;   
    public final @JsOverlay @JsonIgnore SafeHtml getMsgHtml() {
        return SafeHtmlUtils.fromTrustedString(msg);
    }
}
```

Must be `final` and annotated with `@JsOverlay` so GWT compiler understands that this method doesn't exist in the instance, and use the method as a static method instead. Also, the `@JsonIgnore` annotation is added so the server side serializer library does not include the getter in the final JSON. Alternatively, you can use a non-bean friendly method so the parser library does not include the property during serialization. We internally ALWAYS add `final @JsOverlay @JsonIgnore` to all those extension methods, in this exact order.

This extension method will be used intensively to be able to use all other java types in DTOs writing a reasonable clean and organized code.

### Operating with streams and collections 📝

First of all, collections are not so critical. The first thing most people miss when it sees that you are forced to use arrays is to be able to use lists or sets. You must understand that DTOs represent data to be transmitted, so in a kind of simplify perspective, they represent the scheme of a JSON string. Those structures are immutables, you either encode it or decode, but the encoded message is never mutated. You MUST think that way to be to use the DTO strategy successfully. So if the DTO must be treated as an immutable data structure, collections are not that useful. And, in our experience, the actual data is frequently transformed or reduced to some other view friendly structure. So most of the time what you actually need is a fluent API to transform the data into some final result and not the collection itself. And since java 8 we have `Stream.of` that accept an array and you can declaratively express the collection transformation.

**Use streams as much as possible** to create and consume DTOs. For example, in our server-side entities, we frequently have a method `toDto` that will map collections to arrays this way `dto.fooArray = entity.fooList.stream().toArray(Foo[]::new);`. And we frequently consume this array in the client side presenters using `Stream.of(dto.fooArray).count()` or `Stream.of(dto.fooArray).filter(f -> f.label.equals("bar")).collect(toList())`.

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