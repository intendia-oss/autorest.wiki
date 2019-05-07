This strategy is used to specify JSON models compatibles with Java servers and GWT clients. It consists on limiting the Java language features to the common denominator between the client side (GWT Java and Javascript JSON) and the server side (Java and some JSON codec library like Jackson or Gson).
![image](https://user-images.githubusercontent.com/1042225/40441171-84db5032-5ec0-11e8-948e-434eaf661607.png)

A basic example of the [nominatim](https://github.com/ibaca/autorest-nominatim-example) REST service model defined using this strategy:
```java
@JsType(isNative = true, namespace = JsPackage.GLOBAL, name = "Object") class SearchResult {
    public String display_name; //ex: "Málaga, Provincia de Málaga, Andalusia, Spain"
    public String lat, lon; //ex: lat: "36.7210805", lon: "-4.4210409"
    public double importance; //ex: 0.73359836669253
}
```
The type `SearchResult` is what we call a **DTO**. And this DTO can be serialized or deserialized in the server using default configuration of almost any JSON encoding library (tested on Jackson and Gson) and also can be serialized or deserialized in the client side using just native `JSON.stringify` and `JSON.parse` and it will work in GWT [JsInterop](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJsInterop.html). This is the whole point, we want to define our REST models using Java, and we want to be able to use this common model on both sides. 

The `@JsType` annotation might be a bit scary, but it just means, in the GWT context, that this type is a plain Javascript Object and not an actual java class, and it is this _"is not an actual java class"_ what will make it so **limited**.

On the other hand, the DTO strategy has the big advantage of being super-lightweight on the client side. This strategy does not generate client-side code, it doesn't increment compilation times, and it uses the natively parsed JSON response. Almost all other strategies force you to create a parallel tree of instances, and it copies all values from the parsed JSON to the final "pure java" structure. Those strategies have other advantages, and... actually, this DTO strategy is all about limitations. So if eventually, these limitations don't fit your needs, you will get forced to use those other strategies like [gwt-jackson](https://github.com/nmorel/gwt-jackson).

Dealing with DTOs is easy! You only need to follow a few rules detailed here with examples. 

## Compatible types 🔢

DTOs are classes annotated with `@JsType(namespace = GLOBAL, name = "Object", isNative = true)` and all its fields are of any of these types **compatible types**:
* **Primitive types** (only byte, short, int, long*, float, double, boolean, chart)  
* **Boxed types** (only Boolean, Double)
* **String**
* **Arrays of** a compatible type
* **DTOs** (yep, this is recursive!)

DTOs have these limitations (because in the client side DTO instances are `Objects` instantiated by the JSON.parse function):
* primitive fields do not have default values (this also means primitive field might be null on the client side!)
* long primitives can be used but must be between `[-2^44, 2^44]` ([more info](https://github.com/intendia-oss/autorest/issues/12))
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

## Getters and setters 📚 

As you can see in previous examples, getter and setter aren't used. We strongly discourage using it. DTOs MUST not have any behavior, only data. Getters and setter add no value, nor clarity. So, **always** declare fields as fields, no getters/setters.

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

## Unsupported value types 🔴 

List of common value types and the recommended strategy:

| Type | Encode | Decode |
|------|--------|--------|
| Short* | `dec == null ? null : Double.valueOf(dec)` | `enc == null ? null : enc.shortValue()` |
| Integer* | `dec == null ? null : Double.valueOf(dec)` | `enc == null ? null : enc.intValue()` |
| Byte* | `dec == null ? Double.valueOf(dec)` | `enc == null ? null : enc.byteValue()` |
| Long | `dec.toString()` | `Long.valueOf(enc)` |
| Date | `(double) dec.getTime()` | `new Double((long) enc)` |
| Date (seconds) | `(int) (dec.getTime() / 1000L)` | `new Date(enc * 1000L)` |
| BigInteger | `dec.toString()` | `new BigInteger(enc)` |
| BigDecimal | `dec.toString()` | `new BigDecimal(enc)` |
| Enum | `dec.ordinal()` | `Enum.values[enc]` |

_*Note that non-nullable boxed type it is **always** recommended to transport them as primitive types._ 

Other boxed types might be useful if you need to transport nullable values, so `Short`, `Integer` and `Byte` should only be used as `@Nullable Short`, etc. And the encoder and decoder should be safeguarded as `x == null ? null : encode/decode`. If your domain excludes some values, for example, a 0 date might represent `null` or and enum ordinal 0 means _default/fallback/unknown_, in this case, it is recommended to use a primitive type instead of a `@Nullable Double`.
```java
public @Nullable Double createAt; // strategy 1, using nullable Double
public final @JsOverlay @JsonIgnore Date getCreatedAtDate() { 
    return createdAt == null ? null : new Date(createdAt.longValue)); }
public final @JsOverlay void setCreatedAtDate(@Nullable Date createdAt) { 
    this.createdAt = createdAt == null ? null : (double) createdAt.getTime(); }

public int createAt; // strategy 2, using zero int
public final @JsOverlay @JsonIgnore Date getCreatedAtDate() { 
    return createdAt == 0 ? null : new Date(createdAt * 1000L)); }
public final @JsOverlay void setCreatedAtDate(@Nullable Date createdAt) { 
    this.createdAt = createdAt == null ? 0 : (int) (createdAt.getTime() / 1000L); }
```
It is strongly recommended that you always access the value using the extension method, so you are sure that the final codec is only in one place. *NEVER* extract the nullability or codec logic out of the DTO or you will end up with an encoding mess! PLEASE, be conscious that for unsupported-value-types you need to choose an encoding technique, this decision *MUST* always be annotated in the overlay-getter/setter just below the field itself! **DO NOT** move the overaly-getter/setter down to the "method" section, place it always just in the next line because the encoding is part of the definition of the field and must be as near as possible. This is NOT a java class, this is a JsInterop DTO.

### Enums 🏷 

You can either choose to serialize the enum as `int` or as `String`. In both cases it is strongly recommended to add the getter and setter as an extension method, so you can assert the correctness of the unsafe primitive representation. A `TypeEnum` serialized as `String` will looks like:
```java
public String type;
public final @JsOverlay @JsonIgnore TypeEnum getTypeEnum() { return TypeEnum.valueOf(type); }
public final @JsOverlay @JsonIgnore void setTypeEnum(TypeEnum type) { this.type = type.name(); }
```

If you are going to transmit a lot of data, you may prefer to use the ordinal approach:
```java
public int type;
public final @JsOverlay @JsonIgnore TypeEnum getTypeEnum() { return TypeEnum.values()[type]; }
public final @JsOverlay @JsonIgnore void setTypeEnum(TypeEnum type) { this.type = type.ordinal(); }
```

**TIP:** `TypeEnum.values()` returns a new instance each time (at least in GWT) so if you are using ordinal as a performance improvemente, it is a good idea to save `TypeEnum.values()` in a constant too.

### Streams and Collections 📝

First of all, collections are not so critical. The first thing most people miss when it sees that you are forced to use arrays is to be able to use lists or sets. You must understand that DTOs represent data to be transmitted, so in a kind of simplify perspective, they represent the scheme of a JSON string. Those structures are immutables, you either encode it or decode, but the encoded message is never mutated. You MUST think that way to be to use the DTO strategy successfully. So if the DTO must be treated as an immutable data structure, collections are not that useful. And, in our experience, the actual data is frequently transformed, filtered and reduced to some other view friendly structure. So most of the time what you actually need is a fluent API to transform the data into some final result and not the collection itself. And since java 8 we have `Stream.of` that accept an array and you can declaratively express the collection transformation.

**Use streams as much as possible** to create and consume DTOs. For example, in our server-side entities, we frequently have a method `toDto` that will map collections to arrays this way `dto.fooArray = entity.fooList.stream().map(Foo::toDto).toArray(FooDto[]::new);`. And we frequently consume this array in the client side presenters using `Stream.of(dto.fooArray).count()` or `Stream.of(dto.fooArray).filter(f -> f.label.equals("bar")).collect(toList())`.

It is strongly encouraged to use the `Stream` approach as much as possible, you will find it much more clean, descriptive and performant at the same time. But if your code end up requiring the whole collection in multiple place you can alway add the collection extension method:
```java
public Foo[] foos;
public final @JsOverlay @JsonIgnore List<Foo> getFooList() { return Arrays.asList(foos); }
public final @JsOverlay void setFooList(List<Foo> fooList) { foos = fooList.toArray(new Foo[0]); }
```
_Note that the returned list is immutable._

### Inheritance 💀

Try to avoid it! but if you really need it [this is a possible implementation](https://gist.github.com/ibaca/89a2056a862a15c24cb93cdcff908b1f).

### And there's more! 📝 

If you want to keep reading about, check out [this document of GWT JavaScript Interoperability](https://docs.google.com/document/d/10fmlEYIHcyead_4R1S5wKGs1t2I7Fnp_PaNaa7XTEk0/edit).