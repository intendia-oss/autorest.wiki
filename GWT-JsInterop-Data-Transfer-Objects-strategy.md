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