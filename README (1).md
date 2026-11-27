# CampusBoot

A tiny Spring Boot-style framework built with **custom annotations** and **Java Reflection** (Java 11+, no external libraries).

| | |
|---|---|
| **Name** | Jubayer Ahmed |
| **ID** | IT-24027 |

## About

CampusBoot shows that `@Component`, `@Value`, `@GetMapping` and friends are not magic, only annotations plus reflection. The project contains:

- **Annotations:** `@Component`, `@Value`, `@Range`, `@Route`
- **Container:** a mini IoC container with value injection
- **Validator:** checks `@Range` fields
- **Router:** maps a URL path to a method using `@Route`

## How to Run

Put all `.java` files in one folder (default package), then:

```
javac *.java
java Main
```

Or open the project in IntelliJ IDEA and run `Main.main()`.

## Output

![Output](output.png)

Text version:

```
[Container] Registered: gradeController (GradeController)
[Container] Skipped: ReportPrinter (no @Component)
[Container] Injected: app.name -> GradeController.appName
[Container] Injected: app.passMark -> GradeController.passMark
--- Validation ---
VIOLATION: score - Score must be between 0 and 100 (actual: 120)
OK
VIOLATION: semester - Value out of range (actual: 15)
--- Routing ---
[Router] /hello -> Welcome to CampusBoot
[Router] /status -> Pass mark is 40
[Router] /unknown -> 404 Not Found: /unknown
```

## Source Code

## Part A: Annotations

### Component.java

```java
import java.lang.annotation.*;

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface Component {
    String value() default "";
}
```

### Value.java

```java
import java.lang.annotation.*;

@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Value {
    String value();
}
```

### Range.java

```java
import java.lang.annotation.*;

@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Range {
    int min();
    int max();
    String message() default "Value out of range";
}
```

### Route.java

```java
import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Route {
    String value() default "";
    String path() default "";
}
```

## Part B: Container

### Container.java

```java
import java.lang.reflect.Field;
import java.util.*;

public class Container {
    private final Map<String, Object> beans = new LinkedHashMap<>();

    public void scan(Class<?>... classes) {
        for (Class<?> cls : classes) {
            Component comp = cls.getAnnotation(Component.class);
            if (comp == null) {
                System.out.println("[Container] Skipped: " + cls.getSimpleName() + " (no @Component)");
                continue;
            }
            try {
                String name = comp.value();
                if (name.isEmpty()) {
                    String s = cls.getSimpleName();
                    name = Character.toLowerCase(s.charAt(0)) + s.substring(1);
                }
                Object instance = cls.getDeclaredConstructor().newInstance();
                beans.put(name, instance);
                System.out.println("[Container] Registered: " + name + " (" + cls.getSimpleName() + ")");
            } catch (Exception e) {
                throw new RuntimeException("Cannot create bean for " + cls.getName(), e);
            }
        }
    }

    public void injectValues(Map<String, String> config) {
        for (Object bean : beans.values()) {
            for (Field field : bean.getClass().getDeclaredFields()) {
                Value v = field.getAnnotation(Value.class);
                if (v == null) continue;

                String key = v.value();
                String raw = config.get(key);
                if (raw == null) continue;

                try {
                    field.setAccessible(true);
                    if (field.getType() == int.class || field.getType() == Integer.class) {
                        field.set(bean, Integer.parseInt(raw));
                    } else {
                        field.set(bean, raw);
                    }
                    System.out.println("[Container] Injected: " + key + " -> "
                            + bean.getClass().getSimpleName() + "." + field.getName());
                } catch (IllegalAccessException e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }

    public Object getBean(String name) {
        return beans.get(name);
    }

    public Collection<Object> getBeans() {
        return beans.values();
    }
}
```

## Part C: Validator

### Validator.java

```java
import java.lang.reflect.Field;
import java.util.*;

public class Validator {
    public static List<String> validate(Object obj) {
        List<String> violations = new ArrayList<>();
        for (Field field : obj.getClass().getDeclaredFields()) {
            Range r = field.getAnnotation(Range.class);
            if (r == null) continue;
            if (field.getType() != int.class) continue;
            try {
                field.setAccessible(true);
                int value = field.getInt(obj);
                if (value < r.min() || value > r.max()) {
                    violations.add(field.getName() + " - " + r.message() + " (actual: " + value + ")");
                }
            } catch (IllegalAccessException e) {
                throw new RuntimeException(e);
            }
        }
        return violations;
    }
}
```

## Part D: Router

### Router.java

```java
import java.lang.reflect.Method;

public class Router {
    public static String dispatch(Container c, String path) {
        for (Object bean : c.getBeans()) {
            for (Method m : bean.getClass().getDeclaredMethods()) {
                Route route = m.getAnnotation(Route.class);
                if (route != null && pathOf(route).equals(path)) {
                    try {
                        m.setAccessible(true);
                        return (String) m.invoke(bean);
                    } catch (Exception e) {
                        throw new RuntimeException(e);
                    }
                }
            }
        }
        return "404 Not Found: " + path;
    }

    private static String pathOf(Route r) {
        return r.path().isEmpty() ? r.value() : r.path();
    }
}
```

## Starter Code

### GradeController.java

```java
@Component("gradeController")
public class GradeController {
    @Value("app.name")     private String appName;
    @Value("app.passMark") private int passMark;

    @Route("/hello")
    public String hello() { return "Welcome to " + appName; }

    @Route("/status")
    public String status() { return "Pass mark is " + passMark; }
}
```

### ReportPrinter.java

```java
public class ReportPrinter { }
```

### Student.java

```java
public class Student {
    @Range(min = 0, max = 100, message = "Score must be between 0 and 100")
    private int score;

    @Range(min = 1, max = 12)
    private int semester;

    public Student(int score, int semester) { this.score = score; this.semester = semester; }
}
```

### Main.java

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Map<String,String> config = new HashMap<>();
        config.put("app.name", "CampusBoot");
        config.put("app.passMark", "40");

        Container container = new Container();
        container.scan(GradeController.class, ReportPrinter.class);
        container.injectValues(config);

        System.out.println("--- Validation ---");
        for (Student s : List.of(new Student(120, 5), new Student(85, 5), new Student(70, 15))) {
            List<String> errors = Validator.validate(s);
            if (errors.isEmpty()) System.out.println("OK");
            else errors.forEach(e -> System.out.println("VIOLATION: " + e));
        }

        System.out.println("--- Routing ---");
        for (String p : new String[]{"/hello", "/status", "/unknown"})
            System.out.println("[Router] " + p + " -> " + Router.dispatch(container, p));
    }
}
```

## Part E: Reflection Questions

1. If @Retention(RetentionPolicy.RUNTIME) is forgotten, the default retention is CLASS, so the annotation is stored in the .class file but is not available to the JVM at runtime. Reflection methods like isAnnotationPresent() and getAnnotation() would return false/null. As a result no bean would be registered, no value injected, no validation done and every route would return 404.

2. @Component -> Spring @Component, @Value -> Spring @Value, @Range -> Bean Validation @Min/@Max, @Route -> @GetMapping/@RequestMapping. Real Spring also does dependency injection with @Autowired (beans wiring other beans), which CampusBoot does not do. It also provides scopes, AOP, classpath scanning and an embedded HTTP server.

3. setAccessible(true) is powerful because it lets frameworks read and write private fields and call private methods, which makes injection and validation possible without changing the class. It is risky because it breaks encapsulation, so code can bypass rules and invariants of a class. It can also create security and maintenance problems, since internal details may change.
