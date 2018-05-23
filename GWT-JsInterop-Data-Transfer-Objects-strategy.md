## With Classes

From:

```java
class FirstClass extends JavaScriptObject { ... }
```

... to:

```java
 @JsType(namespace = GLOBAL, name = "Object", isNative = true)
 class FirstClass { ... }
```

## Getting and accesing data

From:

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

## Operating with lists

From:

```java
public final List<VuCardIw> getVuCardIws() { return JsUtil.asJavaList(getVuCardIwsRaw()); }
public final native OverlayVuCardIw[] getVuCardIwsRaw() /*-{ return this.vuCardIws || []; }-*/;```
```

... to:

```java
public Type[] typeList;
public final @JsOverlay @JsonIgnore List<Type> getTypeList() { return Arrays.asList(typeList); }
```

## Dealing with enums

From:

```java
public final TypeEnum getType() { return TypeEnum.valueOf(getTypeRaw()); }
public final native String getTypeRaw() /*-{ return this.type; }-*/;
```

... to:

```java
public String type;
public final @JsOverlay @JsonIgnore TypeEnum getTypeEnum() { return TypeEnum.valueOf(type); }
public final @JsOverlay @JsonIgnore void setTypeEnum(AnEnum.Type type) { this.type = type.name(); }
```