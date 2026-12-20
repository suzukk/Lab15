# F.CSA313 – Lab 15: Git Workflow, PR Review and CI

**Оюутны нэр:** С.Тэргэл
**Оюутны код:** B232270011
**Хичээл:** F.CSA313 – Software Quality Assurance
**Сэдэв:** Git Workflow, Pull Request Review and Continuous Integration

---

## 1. Зорилго

Энэхүү лабораторийн ажлын зорилго нь Git ашиглан feature branch үүсгэх, Pull Request (PR) нээх, Code Review хийх, GitHub Actions ашиглан Continuous Integration (CI) шалгалтуудыг автоматжуулах юм.

Мөн Checkstyle болон JaCoCo хэрэгслүүдээр кодын чанар, тестийн хамралтыг шалгаж, зориудаар үүсгэсэн алдаануудыг CI pipeline-аар илрүүлж засах дадлага хийсэн.

## 2. Ашигласан технологи

| Технологи | Хувилбар |
|---|---|
| Operating System | Arch Linux |
| Java | OpenJDK 17.0.21.0.3 |
| Apache Maven | 3.10.0 |
| JUnit Jupiter | pom.xml тохиргоо |
| Checkstyle | 9.3 |
| JaCoCo | 0.8.12 |
| Git | GitHub SSH |
| CI | GitHub Actions |

Ашигласан Java хувилбарыг `java -version` командаар шалгасан.

```text
openjdk version "17.0.21.0.3" 2026-10-24
OpenJDK Runtime Environment (build 17.0.21.0.3+1)
OpenJDK 64-Bit Server VM (build 17.0.21.0.3+1, mixed mode, sharing)
```

Maven болон Java орчны мэдээллийг `mvn -version` командаар шалгасан.

```text
Apache Maven 3.10.0
Java version: 17.0.21.0.3
OS name: "linux", version: "7.2.11-arch1-1"
Default locale: en_US
Time zone: Asia/Ulaanbaatar
```

## 3. Төслийн бүтэц

```text
Lab15/
├── .github/
│   └── workflows/
│       └── ci.yml
├── src/
│   ├── main/java/mn/edu/must/sqat/
│   │   └── Calculator.java
│   └── test/java/mn/edu/must/sqat/
│       └── CalculatorTest.java
├── results/
│   ├── versions.txt
│   ├── direct-push-rejected.txt
│   ├── mvn-verify-start.txt
│   ├── mvn-verify-pr1.txt
│   ├── mvn-verify-review.txt
│   ├── pr2-1-checkstyle.txt
│   ├── pr2-2-coverage.txt
│   └── pr2-3-green.txt
├── checkstyle.xml
├── pom.xml
├── README.md
├── review-ai.md
└── review-checklist.md
```

## 4. Git Workflow болон Branch Protection

Лабораторийн ажлын хүрээнд `main` branch-д шууд өөрчлөлт оруулахгүйгээр feature branch ашиглан хөгжүүлэлт хийсэн.

Ажлын урсгал:

1. Feature branch үүсгэх.
2. Код болон тест нэмэх.
3. Өөрчлөлтийг commit хийх.
4. GitHub руу push хийх.
5. Pull Request үүсгэх.
6. Code Review болон CI шалгалт хийх.
7. Шалгалтууд амжилттай болсны дараа merge хийх.

### 4.1 Branch Protection тохиргоо

`main` branch-д дараах хамгаалалтын дүрмүүдийг тохируулсан.

| Тохиргоо | Утга |
|---|---|
| Require a pull request | Enabled |
| Required approvals | 0 |
| Required status check | `build` |
| Require branches to be up to date | Enabled |
| Block force pushes | Enabled |
| Direct push | Хориглосон |

### 4.2 Шууд Push хийх оролдлого

`main` branch руу шууд push хийхэд GitHub repository rules зөрчигдсөн тул үйлдлийг хориглосон.

```text
remote: error: GH013: Repository rule violations found
remote:
remote: - Changes must be made through a pull request.
! [remote rejected] main -> main
(push declined due to repository rule violations)
```

Энэ нь `main` branch-д өөрчлөлт оруулахдаа Pull Request ашиглах шаардлагатайг баталсан.

Нотолгоо: `results/direct-push-rejected.txt`

## 5. CI шалгалтын бүтэц

`mvn -B verify` командаар дараах гурван үндсэн шалгалтыг ажиллуулсан.

### 5.1 Checkstyle

Java кодын бичиглэлийн дүрмийг шалгана.

- Method нэршил.
- Хаалт ашиглалт.
- Үйлдлийн тэмдэгтийн эргэн тойрны зай.
- Кодын хэв маяг.

Зөрчил илэрвэл build амжилтгүй болно.

### 5.2 JUnit / Surefire

Calculator class-ийн method-үүдийг JUnit ашиглан тестэлсэн.

- Нэмэх.
- Хасах.
- Үржүүлэх.
- Хуваах.
- Хувь тооцоолох.

Тестийн алдаа болон exception тохиолдлуудыг шалгасан.

### 5.3 JaCoCo

JaCoCo ашиглан кодын мөрийн хамралтыг хэмжсэн.

Төслийн шаардлага:

- Line Coverage: хамгийн багадаа 80%.

Хамралт 80%-иас бага бол CI build амжилтгүй болно.

## 6. Pull Request #1 – Multiply and Divide

**Branch:** `feature/multiply-divide`

**Pull Request:** https://github.com/suzukk/Lab15/pull/1

### 6.1 Гүйцэтгэсэн ажил

Calculator class-д дараах method-үүдийг нэмсэн.

- `multiply(int a, int b)` – хоёр бүхэл тоог үржүүлнэ.
- `divide(int a, int b)` – хоёр бүхэл тоог хуваана.

Хуваагч 0 байх үед `IllegalArgumentException` exception үүсгэдэг болгосон.

### 6.2 Тестүүд

Үржүүлэх болон хуваах үйлдлүүдийг хэвийн, сөрөг болон онцгой тохиолдлуудаар шалгасан.

Жишээлбэл:

- Энгийн үржүүлэх.
- Сөрөг тоо үржүүлэх.
- Энгийн хуваалт.
- Бутархай хэсгийг тэг рүү таслах.
- Тэгээр хуваах үед exception үүсэх.

### 6.3 Human Code Review

`review-checklist.md` файлыг ашиглан кодын зөв байдал, тест, уншигдах байдал, аюулгүй байдал, дизайн болон процессын шаардлагуудыг шалгасан.

PR #1 дээр хоёр inline comment бичсэн.

**Finding 1 – Integer Overflow**

`multiply()` method-д их утгуудыг үржүүлэх үед integer overflow үүсэж болохыг анхааруулсан.

**Finding 2 – Integer Division Documentation**

`divide()` method-ийн Javadoc-д бүхэл хуваалтын бутархай хэсгийг таслах үйлдлийг тодорхой тайлбарлах санал өгсөн.

Хоёр дахь саналыг хүлээн авч Javadoc-ийг сайжруулсан.

### 6.4 AI Code Review

AI review-ийн үр дүнг `review-ai.md` файлд хадгалсан.

| Олдвор | Шийдвэр |
|---|---|
| Integer overflow in multiply() | REJECT |
| Integer division documentation | ACCEPT |

Integer overflow-ийн тусгай боловсруулалт нь одоогийн шаардлагад байхгүй тул татгалзсан. Харин Javadoc-ийн тайлбарыг сайжруулах саналыг хүлээн авсан.

### 6.5 PR #1-ийн эцсийн тестийн үр дүн

`results/mvn-verify-review.txt` файлаас:

```text
You have 0 Checkstyle violations.
Tests run: 11, Failures: 0, Errors: 0
All coverage checks have been met.
BUILD SUCCESS
```

| Үзүүлэлт | Үр дүн |
|---|---|
| Checkstyle | 0 violations |
| Нийт тест | 11 |
| Failures | 0 |
| JaCoCo | PASS |
| Maven Build | SUCCESS |

## 7. Pull Request #2 – Percent Calculation

**Branch:** `feature/percent`

**Pull Request:** https://github.com/suzukk/Lab15/pull/2

Энэ PR-ийн хүрээнд `percentOf(int a, int b)` method нэмсэн. CI шалгалтын алдааг илрүүлж засахын тулд гурван өөр төлөвийг дарааллаар үүсгэсэн.

### 7.1 Part A – Checkstyle Red

Эхний хувилбарт зориудаар буруу бичиглэлтэй method нэмсэн.

```java
public double Percent_Of(int a, int b) {
    if (b == 0) return 0;
    return a*100.0/b;
}
```

Checkstyle дараах 6 зөрчлийг илрүүлсэн.

| Зөрчил | Тоо |
|---|---:|
| MethodName | 1 |
| NeedBraces | 1 |
| WhitespaceAround | 4 |
| **Нийт** | **6** |

Үүний улмаас Maven build амжилтгүй болсон.

```text
There are 6 errors reported by Checkstyle
BUILD FAILURE
```

Нотолгоо: `results/pr2-1-checkstyle.txt`

### 7.2 Part B – JaCoCo Red

Дараагийн алхамд зөвхөн Checkstyle-ийн алдаануудыг зассан.

```java
public double percentOf(int a, int b) {
    if (b == 0) {
        return 0;
    }
    return a * 100.0 / b;
}
```

Энэ шатанд шинэ тест хараахан нэмээгүй байсан.

Шалгалтын үр дүн:

```text
You have 0 Checkstyle violations.
Tests run: 11, Failures: 0, Errors: 0
lines covered ratio is 0.70, but expected minimum is 0.80
BUILD FAILURE
```

Checkstyle амжилттай болсон боловч шинэ method-ийн код тестээр бүрэн хамрагдаагүй тул JaCoCo-ийн coverage 70% болсон.

| Үзүүлэлт | Үр дүн |
|---|---|
| Checkstyle | 0 violations |
| Tests | 11 |
| Failures | 0 |
| Line Coverage | 70% |
| Шаардлагатай Coverage | 80% |
| Build | FAILURE |

Нотолгоо: `results/pr2-2-coverage.txt`

### 7.3 Part C – Green CI

Coverage-ийн шаардлагыг хангахын тулд `percentOf()` method-д хоёр тест нэмсэн.

**1. Энгийн хувь тооцоолох тест**

```java
@Test
@DisplayName("percentOf: энгийн хувь")
void percentOfBasic() {
    assertEquals(25.0, calc.percentOf(25, 100), 0.001);
}
```

**2. Хуваарь тэг байх тест**

```java
@Test
@DisplayName("percentOf: хуваарь тэг")
void percentOfZeroDenominator() {
    assertEquals(0.0, calc.percentOf(25, 0), 0.001);
}
```

Эдгээр тестээр method-ийн хоёр өөр нөхцөлийг шалгасан.

Эцсийн Maven шалгалтын үр дүн:

```text
You have 0 Checkstyle violations.
Tests run: 13, Failures: 0, Errors: 0
All coverage checks have been met.
BUILD SUCCESS
```

| Үзүүлэлт | Үр дүн |
|---|---|
| Checkstyle | 0 violations |
| Нийт тест | 13 |
| Failures | 0 |
| JaCoCo | PASS |
| Maven Build | SUCCESS |

Нотолгоо: `results/pr2-3-green.txt`

### 7.4 PR #2 Commit дараалал

| Commit | Тайлбар | CI төлөв |
|---|---|---|
| `e67b3d2` | Deliberate Checkstyle violations | Red |
| `337f958` | Fix Checkstyle formatting | Red |
| `d36b81c` | Add percentOf tests | Green |

Гурван commit-ийг тус тусад нь хадгалж, GitHub Actions дээр CI шалгалтын өөрчлөлтийг ажигласан.

## 8. Эцсийн Git төлөв

Хоёр Pull Request амжилттай merge болсон.

```text
41abca6 Merge pull request #2 from suzukk/feature/percent
169b247 Merge pull request #1 from suzukk/feature/multiply-divide
```

Эцсийн шалгалтаар:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Ингэснээр бүх өөрчлөлт `main` branch-д нэгтгэгдсэн бөгөөд ажлын мод цэвэр болсон.

## 9. Дүгнэлт

Энэхүү лабораторийн ажлаар Git feature branch болон Pull Request ашиглан хөгжүүлэлтийн ажлын урсгалыг хэрэгжүүлж сурсан. Branch Protection тохиргоог идэвхжүүлснээр `main` branch-д шууд push хийхийг хориглож болохыг туршилтаар баталсан. PR #1 дээр Human болон AI Code Review хийж, илэрсэн асуудлуудыг үнэлэн ACCEPT болон REJECT шийдвэр гаргасан. PR #2 дээр зориудаар Checkstyle-ийн зургаан зөрчил үүсгэж, CI тэдгээрийг зөв илрүүлж байгааг шалгасан. Дараа нь Checkstyle-ийн алдааг зассаны дараа JaCoCo coverage 70% болж, 80%-ийн шаардлагыг хангаагүйгээс build амжилтгүй болсон. Хоёр нэмэлт тест бичсэний дараа нийт 13 тест амжилттай ажиллаж, JaCoCo-ийн шаардлагыг хангасан. Ингэснээр CI нь кодын хэв маяг, тестийн зөв байдал болон кодын хамралтыг автоматаар шалгах чухал хэрэгсэл болохыг ойлгож авсан. Эцэст нь хоёр Pull Request-ийг амжилттай merge хийж лабораторийн ажлыг дуусгасан.

## 10. AI ашигласан тухай

ChatGPT-ийг лабораторийн ажлын явцад Git workflow, Pull Request, Branch Protection, Checkstyle болон JaCoCo-ийн талаар ойлголт авах, тестийн хувилбар боловсруулах, Code Review-ийн олдворуудыг тайлбарлах, README-ийн бүтэц болон тайлбар бэлтгэхэд туслах зорилгоор ашигласан.

Кодыг өөрийн Arch Linux орчинд ажиллуулж, Maven болон GitHub Actions-ийн үр дүнг шалгасан.

## 11. Ажиллуулах

Бүх тестийг ажиллуулж Checkstyle болон JaCoCo шалгалтыг хийх:

```bash
mvn -B verify
```

Зөвхөн тест ажиллуулах:

```bash
mvn test
```

JaCoCo HTML тайлан:

```text
target/site/jacoco/index.html
```

JaCoCo CSV тайлан:

```text
target/site/jacoco/jacoco.csv
```
