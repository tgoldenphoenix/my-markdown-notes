# Java Libraries

## Date time

The class `java.util.Date` represents a specific instant in time, with millisecond precision.

The class `java.sql.Timestamp extends Date` is a thin wrapper around `java.util.Date` that allows the JDBC API to identify this as an SQL `TIMESTAMP` value.

Class `LocalDateTime`: A date-time without a time-zone in the ISO-8601 calendar system, such as `2007-12-03T10:15:30` (`yyyy-MM-dd HH:mm:ss`). The `T` in the middle stands for "Time".

`java.time.LocalDate` is a date without a time-zone in the ISO-8601 calendar system, such as 2007-12-03.

`LocalDate` represents **only a calendar date** (year, month, day), while `LocalDateTime` represents **both a calendar date and a wall-clock time** (year, month, day, hour, minute, second, nanosecond). Neither class stores a timezone or UTC offset.

---

You need `.toLocalDateTime()` simply as an intermediate bridge because `java.sql.Timestamp` does not have a `.toLocalDate()` method of its own.

## I/O Streams

k

## HttpClient

kk

## Jackson

In Jackson (the default JSON library in Play Framework and Spring Boot), **serialization** converts a Java object into JSON, and **deserialization** parses JSON back into a Java object.

Jackson relies on standard JavaBeans conventions (which is why Lombok `@Getter`, `@Setter`, `@NoArgsConstructor`, `@Data` pair with it automatically.)

Both Jackson and Swagger inspect a class's **JavaBean properties** (combining fields, getters, and setters) rather than just raw fields.

### ObjectMapper

The `ObjectMapper` is the main class in Jackson that provides functionality for reading and writing JSON.

```java
import java.io.File;
import com.fasterxml.jackson.databind.ObjectMapper;

// Simplest way to create ObjectMapper
ObjectMapper mapper = new ObjectMapper();

// Create ObjectMapper and read JSON from file
ObjectMapper mapper = new ObjectMapper();
File jsonFile = new File("data.json");
MyObject obj = mapper.readValue(jsonFile, MyObject.class);

// Create ObjectMapper and read JSON from InputStream
ObjectMapper mapper = new ObjectMapper();
try (InputStream inputStream = getClass().getResourceAsStream("/data.json")) {
    MyObject obj = mapper.readValue(inputStream, MyObject.class);

// ======
// Important ObjectMapper Methods

// readValue() - Convert JSON to Java Object
// From String
String jsonString = "{\"name\":\"John\", \"age\":30}";
Person person = mapper.readValue(jsonString, Person.class);
    
// From File
Person person = mapper.readValue(new File("person.json"), Person.class);

// From URL
Person person = mapper.readValue(new URL("http://example.com/person.json"), Person.class);

// writeValueAsString() - Convert Java Object to JSON String
Person person = new Person("John", 30);
String jsonString = mapper.writeValueAsString(person);
System.out.println(jsonString); // Output: {"name":"John","age":30}

// convertValue() - Convert Between Types
// Convert from one type to another (useful for Map to Object conversion)
Map<String, Object> map = new HashMap<>();
map.put("name", "John");
map.put("age", 30);

Person person = mapper.convertValue(map, Person.class);
```

### JsonSerializer and JsonDeserializer

k

### Adrepo

`batch.tiktok` does _not_ use `ObjectMapper` directly. Instead, it uses AWS SDK's static wrapper `com.amazonaws.util.json.Jackson` (which wraps a shared Jackson `ObjectMapper` configured with `FAIL_ON_UNKNOWN_PROPERTIES = false`, among other defaults) together with Jackson annotations (`@JsonProperty`, `@JsonCreator`) on its DTOs and enums.

Tiktok response

```json
{
    "code": 0,
    "message": "OK",
    "request_id": "{{request_id}}",
    "data": {
        "list": [
            {
                "campaign_id": "{{campaign_id}}",
                "adgroup_id": "{{adgroup_id}}",
                "campaign_name": "{{campaign_name}}",
                "ad_name": "{{ad_name}}",
                "ad_id_v2": "{{ad_id_v2}}",
                "advertiser_id": "{{advertiser_id}}",
                "campaign_automation_type": "UPGRADED_SMART_PLUS",
                "adgroup_name": "{{adgroup_name}}"
            }
        ],
        "page_info": {
            "page": 1,
            "page_size": 10,
            "total_page": 1,
            "total_number": 1
        }
    }
}
```

Here is the step-by-step flow in `TiktokBaseService.java`:

1. `doGet(uri)` calls `getData(super.doGet(uri, genHeaderList()))`.
2. `getData(...)` parses the full response JSON into PfTiktokResponseDto.java, which matches the outer envelope (`code`, `message`, `request_id`, `data`).
3. If `code == 0` (`isSuccess()`), `getData(...)` returns `pfTiktokResponseDto.getData()` — just the value of `"data"` (deserialized by Jackson into a `LinkedHashMap`).
4. Back on L54, `Jackson.toJsonString(doGet(uri))` re-serializes that `data` object into JSON (`{"list": [...], "page_info": {...}}`), and `Jackson.fromJsonString(..., PfTiktokMasterDto.class)` maps those top-level `list` and `page_info` keys directly onto `PfTiktokMasterDto`.

In `doGetMasterWithPagination()`, pagination is handled with a `do-while` loop over the `page` query parameter:

1. Initialize: Starts with `currentPageNumber = 1`, `totalPages = 0`, and an empty `masterObjectList`.
2. Fetch & parse: Calls `doGet(uri)` (page 1 on the first pass) and maps `data` into `PfTiktokMasterDto`.
3. Read total pages: Extracts `totalPages` from `data.page_info.total_page` (`pfTiktokMasterDto.getPageInfo().getTotalPage()`).
4. Accumulate results: Appends all items from `data.list` (`pfTiktokMasterDto.getList()`) into `masterObjectList`.
5. Advance page: Increments `currentPageNumber` (`++currentPageNumber`) and rebuilds `uri` using `URIBuilder.setParameter("page", ...)` to replace/add the `page` query param.
6. Loop condition: Continues while `currentPageNumber <= totalPages`, then returns the aggregated `masterObjectList` containing items from all pages. (If `total_page` is `0` or `1`, `currentPageNumber` becomes `2` after the first iteration and the loop exits.)

### JsonProperty

We can add the `@JsonProperty` annotation to indicate the property name in JSON.

Let’s use `@JsonProperty` to serialize/deserialize the property _name_ when we’re dealing with non-standard getters and setters:

```java
public class MyBean {
    public int id;
    private String name;

    @JsonProperty("name")
    public void setTheName(String name) {
        this.name = name;
    }

    @JsonProperty("name")
    public String getTheName() {
        return name;
    }
}

// ===================================
// Next is our test:
@Test
public void whenUsingJsonProperty_thenCorrect() throws IOException {
    MyBean bean = new MyBean(1, "My bean");
    
		// Serialization
    String result = new ObjectMapper().writeValueAsString(bean);
    
    assertThat(result, containsString("My bean"));
    assertThat(result, containsString("1"));

    MyBean resultBean = new ObjectMapper()
      .readerFor(MyBean.class)
      .readValue(result); // Deserialization

    assertEquals("My bean", resultBean.getTheName());
}
```

By default, Jackson maps JSON properties based on JavaBean naming conventions: `getName()` / `setName(...)` automatically map to the JSON key `"name"`.

Here, the field `name` is `private`, and the methods are named `getTheName()` and `setTheName(...)`. Without `@JsonProperty("name")`, Jackson would look at those method names and assume the JSON key should be `"theName"` instead of `"name"`.

Because `id` is `public`, Jackson serializes and deserializes it automatically without needing `@JsonProperty`.

## Lombok

Lombok's `@Getter` and `@Setter` work at **compile time**.

**Class-level vs. Field-level:** Placing `@Getter`/`@Setter` on a class generates methods for all non-static fields. Placing it on a single field generates them only for that field (and overrides class-level settings).

### `@Data`

In PfTiktokResponseDto.java, all fields are `private`. Lombok's `@Data` generates public getters/setters (`setReturnCode`, `setMessage`, `setData`, etc.) and a no-arg constructor, which Jackson uses to populate the fields when deserializing JSON.

Without `@Data`:

- Fields without `@JsonProperty` (`message`, `data`) would **not** be mapped by default, because Jackson ignores private fields that have neither a setter nor `@JsonProperty`.
- Also, callers like `pfTiktokResponseDto.getReturnCode()` wouldn't compile without `@Getter` or `@Data`.

## Swagger

`@ApiModelProperty` is an annotation from **Swagger 2 / Springfox** used on Java DTO/model fields or getters to document their schema, description, example values, and validation constraints in generated OpenAPI/Swagger UI documentation.

## Thymeleaf

Trong thymeleaf, `xmlns`: xml name space. `th` là týp đầu ngữ

Thymeleaf syntax:
biến (variable) `${}`
url, links `@{}`
attribute `*{}`
message `#{}`
