## Singleton คืออะไร
Singleton เป็น Design Pattern แบบหนึ่ง ที่มีเป้าหมายหลักเพื่อจำกัดจำนวนของออบเจกต์ที่สร้างขึ้นในระบบให้มีอยู่เพียงหนึ่งตัวเท่านั้น และทั่วไปโค้ดในทุกๆ Module ก็จะสามารถเข้าใช้งานออบเจกต์ที่สร้างนี้ได้ในแบบ Global

## การสร้าง Singleton
การสร้าง Singleton สามารถทำได้หลายวิธี ขึ้นอยู่กับภาษาที่ใช้ในการเขียนด้วย ในที่นี้ตัวอย่างจะเป็นภาษา C# อย่างไรก็ตามถ้าเข้าใจหลักการก็สามารถที่จะปรับไปใช้กับภาษาอื่นๆ ได้เช่นกัน
ซึ่งรูปแบบการสร้าง Singleton อาจแบ่งได้ 2 แบบคือ
1. Eager Initialization
2. Lazy Initialization

### Eager Initialization

ในประเภทนี้ตัวออบเจกต์ จะถูกสร้างขึ้นมาทันทีที่ระบบเริ่มต้นทำงาน ดังนี้

```c#
public sealed class EagerSingleton
{
    // Define varieble of Singleton object here
    private int counter = 0;

    // HERE IS IMPORTANCE PART OF SINGLETON
    private static EagerSingleton instance = new EagerSingleton();
    private EagerSingleton() { }
    public static EagerSingleton Instance
    {
        get
        {
            return instance;
        }
    }
    // ----------

    // Define our public method of Singleton Object below
    public void Add()
    {
        counter++;
    }

    public int Hora()
    {
        return counter;
    }
}
```

ในการเรียกใช้ก็สามารถทำได้ดังนี้

```c#
ActiveSingleton.Instance.Add();
Console.WriteLine(ActiveSingleton.Instance.Hora());     // 1
```

จากข้างต้น องค์ประกอบหลักๆ ของ Singleton จะมี
1. constructor ของคลาสแบบ private เพื่่อไม่ให้สามารถสร้างออบเจกต์จากที่อื่นได้
2. มีตัวแปร static แบบ private ไว้เก็บออบเจกต์ที่สร้างขึ้น (ในที่นี้คือตัวแปรที่ชื่อ `instance`) และสร้าง Static Getter แบบ public ไว้สำหรับปล่อยออบเจกต์ที่สร้างขึ้นออกมา

### Lazy Initialization

สำหรับประเภทนี้ตัวออบเจกต์จะยังไม่ถูกสร้างขึ้นจนกว่าจะมีการเรียกขอใช้งานในครั้งแรก ดังนี้

```c#
public sealed class LazySingleton
{
    private int counter = 0;
    private static LazySingleton instance;

    private LazySingleton() { }

    public static LazySingleton Instance
    {
        get
        {
            if (instance == null)
                instance = new LazySingleton();
            return instance;
        }
    }

    public void Add()
    {
        counter++;
    }

    public int Hora()
    {
        return counter;
    }
}
```

ในการเรียกใช้งานก็จะทำแบบนี้
```c#
LazySingleton.Instance.Add();
Console.WriteLine(LazySingleton.Instance.Hora());     // 1
```

จะเห็นว่าส่วนประกอบหลัก และผลลัพท์ที่ได้เหมือนกัน แต่ให้สังเกตว่าการสร้างออบเจกต์จะไม่เกิดขึ้นจนกว่าจะมีการเรียกใช้ static property `Instance` ในคลาส

ซึ่งจะใช้แบบไหนนั้นขึ้นอยู่กับความต้องการของเรา การสร้างแบบ Lazy มีข้อดีตรงที่ตัว Singleton ของเราจะไม่ทำการกินทรัพยากรของระบบจนกว่ามันจะได้ใช้งานจริงๆ ซึ่งในบางสถานการณ์แบบนี้จะดีกว่า แต่ปัญหาของการสร้างแบบนี้คือต้องระวังในกรณีที่ระบบเรามีการทำงานแบบ Multi-thread

เพื่อให้เห็นภาพให้เราสังเกตในส่วนการสร้างออบเจกต์

```c#
private static LazySingleton instance;

public static LazySingleton Instance
{
    get
    {
        if (instance == null)
            instance = new LazySingleton(); // What if this line take long computation time
        return instance;
    }
}
```

ถ้าสมมติว่า Contructor ของคลาส LazySingleton นั้นมีกระบวนการที่กินเวลายาวนาน เช่น ต้องไปดึงข้อมูลจาก Data source ภายนอก หรือมีการคำนวนซับซ้อนจนกินเวลานาน

ทีนี้ลองสมมติว่า ถ้ามีเธรด(Thread)มากกว่าหนึ่งเธรดเข้ามาใช้งานในระบบแล้วเรียกใช้ `LazySingleton.Instance` พร้อมกัน อะไรจะเกิดขึ้น
แน่นอนมีโอกาสสูงมากที่โค้ดในบรรทัด `instance = new LazySingleton();` จะถูกเรียกมากกว่าหนึ่งครั้ง ที่เป็นแบบนี้ก็เพราะ new LazySingleton() ทำงานช้า ค่าของตัวแปร instance ที่เธรดแต่ละตัวมองเลยยังคงเป็นค่า null ทำให้ทะลุผ่าน if มาได้พร้อมกันนั่นเอง

วิธีการแก้ปัญหานี้ ก็คือการสร้าง critical section ขึ้นมา ซึ่งใน C#.NET เราทำได้โดยใช้มาโครที่ชื่อว่า lock เพื่อบังคับให้มีเธรดเพียงหนึ่งเดียวที่เข้าไปเรียกใช้ constructor ดังนี้

```c#
lock (lockObject)           // begin critical section
{
    if (instance == null) 
        instance = new LazySingleton();
    return instance;
}
```

หรือแบบนี้

```c#
if (instance == null) {         // แอบเช็คดูก่อน
    lock (lockObject)           // begin critical section
    {
        if (instance == null)                   // เช็คอีกรอบ
            instance = new LazySingleton();
    }
}
return instance;
```

ซึ่งแบบล่างจะดีกว่าแบบบน เพราะสามารถลดการใช้ lock โดยไม่จำเป็นได้ ในขณะที่อันบนบังคับใช้ lock ทุกครั้ง ซึ่งการใช้ lock แต่ละครั้งมี overhead ที่สูงกว่าการใช้ if 

โดยแพทเทิร์นแบบข้างล่างนั้นมีชื่อเรียกว่า [Double-Checked Locking](https://en.wikipedia.org/wiki/Double-checked_locking)

แต่อย่างไรก็ดีใน .NET 4.0 ขึ้นไปนั้นยังมีวิธีที่ง่ายกว่า ด้วยการใช้ Lazy<T> Class ซึ่งเป็นคลาสที่มีการ implement locking pattern ข้างต้นให้ ทำให้ได้โค้ดที่สั้นลง

```c#
public sealed class LazyThreadSafeSingleton
{
    private static Lazy<LazyThreadSafeSingleton> instance = new Lazy<LazyThreadSafeSingleton>(() => new LazyThreadSafeSingleton());

    private LazyThreadSafeSingleton() 
    { 
        // Long running process
    }

    public static LazyThreadSafeSingleton Instance
    {
        get
        {
            return instance.Value;
        }
    }
}
```

ตัวคลาส Lazy<T> นั้น ในส่วนของคอนสตรัคเตอร์ที่เราเลือกใช้ในที่นี้คือ `public Lazy (Func<T> valueFactory)` ซึ่งรับพารามิเตอร์เป็นฟังค์ชั่นที่คืนค่าออกมาเป็นออบเจกต์ชนิดที่เราต้องการ โดยค่าดีฟอลต์ของคลาส Lazy<T> นั้นจะถูกเซตให้ใช้โหมด [LazyThreadSafetyMode.ExecutionAndPublication](https://docs.microsoft.com/en-us/dotnet/api/system.threading.lazythreadsafetymode?view=netframework-4.8#System_Threading_LazyThreadSafetyMode_ExecutionAndPublication) ซึ่งจะรับประกันว่า factory function จะถูกเรียกใช้แค่เพียงครั้งเดียวเท่านั้น

## การ Test/Mock 

เพื่อให้เห็นภาพ จึงขอสมมติสถานการณ์แบบนี้

> เราต้องการสร้าง Cache เพื่อแคชข้อมูลจาก API ภายนอก โดยออบเจกต์ของแคชนี้จะต้องมีอยู่ตัวเดียวในระบบ

จากข้างต้น Singleton ก็เป็นตัวเลือกหนึ่งที่สามารถนำมาใช้งานได้ ซึ่งในที่นี้เราได้ design ตัวระบบไว้แบบนี้ครับ

![image](https://drive.google.com/uc?export=view&id=1UL2Ln5RVs6-Y5djjkkqWYLEusorM7b-R)

ส่วนที่เราต้อง implement คือตรงที่แรเงา และในที่นี้เราจะเทสเฉพาะส่วนที่แรเงาด้วยสีน้ำเงิน

เริ่มจากลอจิกของ Cache เราได้ทำการ implement ประมาณนี้

```c#
public sealed class PostCache
{
    private List<Post> data;
    private static Lazy<PostCache> instance = new Lazy<PostCache>(() => new PostCache());

    private PostCache()
    {
        cacheData();
    }

    public static PostCache Instance
    {
        get
        {
            return instance.Value;
        }
    }

    public List<Post> GetAll()
    {
        return data;
    }

    private void cacheData()
    {
        using (var client = new WebClient())
        {
            var jsonString = client.DownloadString("https://jsonplaceholder.typicode.com/posts");
            data = JsonConvert.DeserializeObject<List<Post>>(jsonString);
        }
    }
}

// Model class
public class Post
{
    [JsonProperty("userId")]
    public int UserId { get; set; }
    [JsonProperty("id")]
    public int Id { get; set; }
    [JsonProperty("title")]
    public string Title { get; set; }
    [JsonProperty("body")]
    public string Body { get; set; }
}
```

โค้ดข้างต้นก็คือเมื่อมีการเรียนใช้ Cache ครั้งแรก ก็จะไปทำการดึงข้อมูลมากจาก URL ภายนอกมาเก็บไว้ในระบบ
ซึ่งโค้ดในส่วน Repository จะไปดึงเอาข้อมูลทั้งหมดจาก Cache ผ่านฟังค์ชั่น `GetAll` 

### การเทสในส่วนของ Repository Class

จากโค้ดข้างต้นถ้าเราต้องการให้ทำการเทสในส่วนของ Repository ซึ่งมี Dependency เป็นตัว Cache เราก็ต้องปรับโค้ดในส่วนของ Cache ให้สามารถ Mock ผลลัพท์ที่ออกมาจากฟังค์ชั่น `GetAll` ซึ่งอาจทำได้ดังนี้

```c#
public interface IPostCache
{
    List<Post> GetAll();
}

public sealed class TestablePostCache : IPostCache
{
    // ...

    private static Lazy<IPostCache> instance = new Lazy<IPostCache>(() => new TestablePostCache());

    // ....

    public static IPostCache Instance
    {
        get
        {
            return instance.Value;
        }
    }

    // ....

    #region For Injection Purpose
    public static void Use(IPostCache cacheInstance)
    {
        instance = new Lazy<IPostCache>(() => cacheInstance);
    }

    public static void UseDefault()
    {
        instance = new Lazy<IPostCache>(() => new TestablePostCache());
    }
    #endregion
}
```

โค้ดข้างต้นเราได้ทำการ Decouple โดยสร้าง interface ที่ชื่อ IPostCache ขึ้นมา เพื่อให้ Repository กับ Cache ของเราสามารถผูกกันแบบหลวมๆ ได้ (Loosely-Coupled)
และก็สร้าง static method ขึ้นมาไว้อีกสองตัวคือ `Use` และ `UseDefault` เพื่อใช้สำหรับ Inject Mocking Object เข้าไปในระบบ

### โอ๊ะะะะะ ลืมมเรื่องสำคัญ ลืมแสดงโค้ดในส่วนของคลาส Repository ที่เราจะเทส

```c#
public class FunnyRepository
{
    public Post GetSmallestOne()
    {
        var items = TestablePostCache.Instance.GetAll();
        int minIndex = -1;
        int minValue = int.MaxValue;
        for (int i = 0; i < items.Count; i++)
        {
            var size = items[i].Title.Length + items[i].Body.Length;
            if (size < minValue)
            {
                minValue = size;
                minIndex = i;
            }
        }

        return minIndex >= 0 ? items[minIndex] : null;
    }
}
```

ใน Repository ตัวนี้มีฟังค์ชั่นเดียวไว้หาว่า Post ไหนมีข้อมูลเล็กสุด (คำนวนจากผลรวมของความยาวของฟิลด์ Title กับ Body) เราต้องการ test ฟังค์ชั่นนี้

เนื่องจากเราปรับโค้ดในส่วน `Instance` ที่ออกมาให้มันกลายเป็น `IPostCache` ไปแล้ว ทีนี้้เราก็จะสามารถ Mock ได้แล้ว ดังนี้ (ในที่นี้ใช้ Moq เป็นไลบรารี่ช่วยในการ Mock ซึ่งในที่นี่เพื่อไม่ให้บทความนี้ยาวเกินไป จะขอข้ามการอธิบายในส่วนของการใช้งานครับ +_+)

```c#
private Mock<IPostCache> mockCache;
private FunnyRepository testClass;

[TestInitialize]
public void Setup()
{
    mockCache = new Mock<IPostCache>();
    TestablePostCache.Use(mockCache.Object);
    testClass = new FunnyRepository();
}

[TestCleanup]
public void TearDown()
{
    TestablePostCache.UseDefault();
}

[TestMethod]
public void case_normal_result()
{
    mockCache.Setup(p => p.GetAll()).Returns(new List<Post>()
    {
        new Post() { Id = 1, Title = "1234", Body = "aa longggggg ja" },
        new Post() { Id = 2, Title = "1234", Body = "aa longgggg ja" },
        new Post() { Id = 3, Title = "", Body = "aa super longgggggggggggggg" },
    });

    var result = testClass.GetSmallestOne();

    Assert.AreEqual(2, result.Id);
}

[TestMethod]
public void case_empty_result()
{
    // TODO
}
```

### การเทสในส่วนของ Singleton Class

ทีนี้ถ้าเราต้องการเทสในส่วนของ Cache ล่ะ จะทำอย่างไร? จากแผนภาพก่อนหน้าจะเห็นว่า Singleton ของเรามี Dependency เป็น WebClient และโค้ดเราเรียกใช้ WebClient.DownloadString(string) เราจึงอยากจะ Mock ตัวนี้แต่เพราะ Class ตัวนี้เป็น API ของ .NET แถมยังเป็นคลาสเพียวๆ ไม่มี Interface อะไรมาให้เรา mock ได้เลย ดังนั้นเราจึงต้องหาวิธีการอื่น

ซึ่งวิธีหนึ่งที่เป็นไปได้ก็คือการสร้าง Wrapper Class ขึ้นมาห่อมันอีกทีแบบนี้

```c#
public interface IWebClient : IDisposable
{
    string DownloadString(string address);
}

class WebClientWrapper : IWebClient
{
    private WebClient _client;

    public WebClientWrapper()
    {
        _client = new WebClient();
    }

    public string DownloadString(string address)
    {
        return _client.DownloadString(address);
    }

    public void Dispose()
    {
        _client.Dispose();
    }
}
```

แต่... แค่นี้ยังไม่พอ เพราะแม้เราจะทำแบบ

```c#
using (var client = new WebClientWrapper())
{
    // ....
}
```

เราก็ไม่สามารถ Inject ออบเจกต์ IWebClient ปลอมๆ เข้าไปใส่ตัวแปร client ได้อยู่ดี ดังนั้นเราจึงต้องสร้างอะไรอีกสักตัวหนึ่งเป็นตัวกลางในการผลิตออบเจกต์แบบ IWebClient ซึ่งในที่นี้เราจะเลือกสร้างออกมาในรูปแบบของ Factory Class

```c#
public interface IWebClientFactory
{
    IWebClient GetClient();
}

public class WebClientFactory : IWebClientFactory
{
    public IWebClient GetClient()
    {
        return new WebClientWrapper();
    }

    private class WebClientWrapper : IWebClient
    {
        // เหมือนข้างบน
    }
}
```

โค้ดข้างต้น เราสร้าง Factory Class ขึ้นมา ซึ่งคลาสนี้จะผลิตออบเจกต์แบบ IWebClient ออกมา โดยที่ตัว Factory นี้ implement interface ชื่อ IWebClientFactory

จากนั้นเราก็ปรับแก้ Cache Class ของเรา ดังนี้

```c#
public sealed class TestablePostCache : IPostCache
{
    // same as above...

    // Add this line
    private static IWebClientFactory factory = new WebClientFactory();

    // same as above...

    // แก้โค้ดใหม่
    private void cacheData()
    {
        using (var client = factory.GetClient())
        {
            var jsonString = client.DownloadString("https://jsonplaceholder.typicode.com/posts");
            data = JsonConvert.DeserializeObject<List<Post>>(jsonString);
        }
    }

    #region For Injection Purpose
    // ....

    public static void UseFactory(IWebClientFactory factory)
    {
        TestablePostCache.factory = factory;
    }

    public static void UseDefaultFactory()
    {
        factory = new WebClientFactory();
    }
    #endregion
}
```

เราปรับโดยการเพิ่มให้สามารถ inject factory เข้าไปได้ด้วยทำให้เราสามารถ inject `mock factory` ที่จะผลิต `mock webclient` ออกมาได้ ตัวอย่างในส่วนของการเทสก็จะเป็นแบบนี้

```c#
[TestMethod]
public void can_cache_properly()
{
    var mockFactory = new Mock<IWebClientFactory>();
    var mockClient = new Mock<IWebClient>();
    mockFactory.Setup(p => p.GetClient()).Returns(mockClient.Object);

    // inject faked factory to Our Testing Singleton Object
    TestablePostCache.UseFactory(mockFactory.Object);

    // mock return value of WebClient
    // Since, we hard code parameter of DownloadString anyway, so we have no point to validate parameter of DownloadString
    mockClient.Setup(p => p.DownloadString(It.IsAny<string>())).Returns(@"
        [
            {
            ""userId"": 1,
            ""id"": 2,
            ""title"": ""title"",
            ""body"": ""body""
            }
        ]");

    // Let our cache run
    var results = TestablePostCache.Instance.GetAll();

    Assert.AreEqual(1, results.Count);
    Assert.AreEqual(1, results[0].UserId);
    Assert.AreEqual(2, results[0].Id);
    Assert.AreEqual("title", results[0].Title);
    Assert.AreEqual("body", results[0].Body);
}
```

โค้ดข้างต้น เราทำการ Setup ให้ฟังค์ชั่น `GetClient` ของ Mock Factory ปล่อย Mock WebClient ที่มีการเตรียมจัดฉากผลลัพท์ของ DownloadString เอาไว้แล้ว

เท่านี้ก็เรียบร้อยแล้วครับสำหรับการทำ Unit Test

## ความเหมือน และแตกต่างของ Singleton กับ Static Class

ถ้าจะว่าไปแล้ว Singleton ก็มีลักษณะที่คล้ายกับ Static Class ได้ ซึ่งอันที่จริงเราสามารถ implement Singleton ด้วย Static Class ได้เลย เพียงแต่โค้ดที่ได้อาจจะไม่ค่อยสวยงาม และเอาไปใช้ในการเขียนเทสได้ลำบาก ในที่นี้เลยเลือกไม่นำเสนอวิธีการเช่นนั้นนะครับ

ทีนี้ถ้าพูดถึงความเหมือนหรือต่างอาจสรุปได้ดังนี้

### จุดเหมือน
 - เข้าถึงแบบ Global ได้เช่นเดียวกัน

### จุดต่าง
 - Singleton คือ ออบเจกต์จริงๆ แต่ Static Class ไม่ใช่ออบเจกต์ทำให้ไม่สามารถใช้คุณสมบัติแบบคลาสทั่วไปได้ เช่น ไม่สามารถ Implement interface ไม่สามารถส่งออบเจกต์ตัวเข้าไปเป็นอาร์กิวเมนต์ในฟังค์ชั่นอื่นๆ ได้

ในภาพรวม Singleton จะใช้งานได้ยืดหยุ่นมากกว่า Static Class

## ข้อดี / ข้อเสีย / ข้อควรระวังของการใช้ Singleton

### ข้อดี
 - สามารถใช้สร้าง Global ออบเจกต์ในระบบที่จำกัดจำนวนไว้สูงสุดแค่หนึ่งตัว จึงเหมาะเอาไว้ทำเป็น Cache, Configuration Class
 - เนื่องจากเป็นออบเจกต์จริงๆ ทำให้ได้คุณสมบัติของคลาสมาเต็มที่ ไม่ว่าจะเป็นการสืบทอด, การ implement หรือแม้แต่ตัว Instance ที่ผลิตออกมายังสามารถโยนไปเป็นพารามิเตอร์ให้ฟังค์ชั่นอื่นๆ ในระบบใช้งานได้ ซึ่งนับว่าเป็นข้อแตกต่างที่สำคัญ เมื่อเทียบกับ Static Class

### ข้อเสีย / ข้อควรระวัง
 - การทำ Unit Test ยุ่งยากขึ้น
 - ในกรณีที่ใช้ Lazy Initialization ต้องระวังในเรื่องของ Multi-Thread
 - ไม่ควรใช้ Singleton พร่ำพรื่อโดยไม่จำเป็น ให้พิจารณาว่าแค่ Static Class  สามารถตอบโจทย์เราได้อยู่แล้วหรือเปล่า เช่น ถ้าแค่อยากได้คลาสที่เอาไว้รวบรวมฟังค์ชั่นที่ทำครั้งเดียวจบไม่ได้มีการเก็บ State อะไรไว้ใช้ต่อ เลือกใช้ Static Class จะดีกว่า

## IoC Container + Singleton = ทางเลือกที่ดีกว่า
เราสามารถ Implement Singleton ในลักษณะของ Single Instance โดยผ่านตัว IoC Container ได้ ซึ่งจะให้ผลดีกว่ามากในเรื่องของการเขียน Test ซึ่งถ้าโปรเจกต์ที่มีการใช้ IoC Container อยู่แล้วควรทำด้วยวิธีนั้นจะดีกว่า

สำหรับ โค้ดตัวอย่างแบบสมบูรณ์สามารถดาวน์โหลดได้จาก [Repo](https://github.com/Etc3tera/singleton-example)