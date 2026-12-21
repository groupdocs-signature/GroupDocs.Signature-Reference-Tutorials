---
categories:
- Java Document Processing
date: '2026-12-21'
description: 了解如何使用 GroupDocs.Signature 检查文件扩展名 java 并验证文档格式。本分步指南展示了检测、验证以及实现稳健 Java
  文件处理的最佳实践技巧。
images:
- /java/advanced-options/groupdocs-signature-java-file-format-support/og-image.png
keywords:
- check file extension java
- validate file type java
- detect file format java
- java file format validation
- java document processing
lastmod: '2026-12-21'
linktitle: Java 文件格式检测指南
og_description: 使用 GroupDocs.Signature 检查文件扩展名 java。了解如何在 Java 中检测、验证并保护文档类型——完整代码、常见陷阱及性能技巧。
og_image_alt: Guide to detecting and validating file formats in Java using GroupDocs.Signature
og_title: 检查文件扩展名 java – 检测并验证文档类型
schemas:
- author: GroupDocs
  dateModified: '2026-12-21'
  description: Learn how to check file extension java and validate document formats
    using GroupDocs.Signature. Complete guide with code examples, troubleshooting
    tips, and best practices for document type checking.
  headline: Java file format detection – validate and check document types
  type: TechArticle
- questions:
  - answer: Change the `<version>` tag in your `pom.xml` to the desired version, then
      run `mvn clean install`. Always review the [release notes](https://releases.groupdocs.com/signature/java/)
      for breaking changes.
    question: How do I update my GroupDocs.Signature library version in Maven?
  - answer: Yes. The library performs content‑based validation, so a file renamed
      from `.exe` to `.pdf` will be rejected as not a valid PDF during processing.
      `getSupportedFileTypes()` only lists formats the library can handle; you still
      need to attempt opening the file to verify its true type.
    question: Can GroupDocs.Signature detect file formats even if the extension is
      wrong?
  - answer: The free trial gives immediate access but includes evaluation watermarks
      and some feature limits. A temporary license provides full feature access for
      30 days without watermarks, ideal for thorough testing in a production‑like
      environment.
    question: What's the difference between a free trial and temporary license?
  - answer: 'Return a concise error like “Unsupported format. Supported extensions
      are: .pdf, .docx, .xlsx, .png, .jpg.” Log the incident for security monitoring
      and consider notifying the user with a UI tooltip that lists allowed types.'
    question: How should I handle unsupported file formats in my application?
  - answer: Yes, but you must supply the password when creating the `Signature` instance.
      Format detection itself does not require the password, but any subsequent processing
      (e.g., adding a signature) will.
    question: Does GroupDocs.Signature work with encrypted or password‑protected files?
  type: FAQPage
tags:
- file-validation
- java-libraries
- document-management
- format-detection
- java check file extension
title: 检查文件扩展名 java – 检测并验证文档类型
type: docs
url: /zh/java/advanced-options/groupdocs-signature-java-file-format-support/
weight: 1
---

# 检查文件扩展名 java – 检测和验证文档类型

在处理文档之前，最常见的任务之一是**检查文件扩展名 java**。  

是否曾经上传文件后，因格式不符合预期而导致应用崩溃？你并不孤单。在 Java 中检测和验证文件格式对于构建健壮的文档处理应用至关重要——但这比仅检查文件扩展名要复杂得多（扩展名很容易被伪造或不正确）。

在本指南中，你将学习如何使用 GroupDocs.Signature 在 Java 中可靠地检测文件格式，这个强大的库超越了简单的扩展名检查。无论是构建文档管理系统、验证用户上传，还是与云存储服务集成，你都将发现处理多种文档类型的实用技术。

**你将学习：**
- 如何在 Java 中以编程方式检索受支持的文件格式
- 何时使用基于库的检测与内置 Java 方法
- 验证文件类型时的常见陷阱（以及如何避免）
- 真实场景的集成案例和性能优化技巧
- 格式检测问题的故障排除策略

完成后，你将拥有一个可直接嵌入 Java 应用的可用实现。让我们先确保你已准备好所有必需的东西，开始吧。

## 快速答案
- **检查文件扩展名 java 的最快方法是什么？** 使用 `Signature.getSupportedFileTypes()` 检索完整列表，并将文件的扩展名与其进行比较。  
- **使用 GroupDocs.Signature 是否需要许可证？** 免费试用可用于开发；永久许可证可移除所有评估限制。  
- **我可以在不读取整个文件的情况下验证上传吗？** 可以——GroupDocs.Signature 检查文件头部，这比加载整个文档要便宜得多。  
- **GroupDocs.Signature 支持多少种格式？** 超过 50 种输入和输出格式，包括 PDF、DOCX、XLSX、PPTX、JPG、PNG 等。  
- **缓存格式列表是否必要？** 缓存可消除重复的反射开销，提高高并发服务的吞吐量。

## 什么是检查文件扩展名 java？

**检查文件扩展名 java** 指通过检查文件的二进制头部和元数据来验证文件的真实类型，而不是仅仅信任文件名后缀。这种方法可以阻止恶意重命名的文件逃过检测，保护系统免受安全风险，并确保只有受支持的文档类型进入处理流水线。

## 为什么在格式检测中使用 GroupDocs.Signature？

GroupDocs.Signature 支持 **50+** 种输入和输出格式——包括 PDF、DOCX、XLSX、PPTX、PNG 和 JPG——并且能够在不将整个文件加载到内存的情况下处理数百页的文档。其基于内容的检测验证实际的文件结构，消除纯扩展名检查产生的误报。

## 前置条件

在深入文件格式检测之前，请确保已准备好以下必备条件：

### 必需的库和版本
- **GroupDocs.Signature Library**：版本 23.12 或更高（我们将使用最新的稳定版）
- **Java Development Kit**：JDK 1.8 或更高（推荐使用 JDK 11+ 以获得更好性能）
- **Build tool**：Maven 3.x 或 Gradle 6.x 用于依赖管理

### 环境设置要求

你应该熟悉：
- 基本的 Java 编程概念（类、循环、导入）
- 使用 Maven 或 Gradle 管理依赖
- 从 IDE 或命令行运行 Java 应用

**快速提示：** 如果你处理大文档或计划并发处理文件，请为 JVM 分配足够的堆内存（我们稍后会讨论优化）。

## 为 Java 设置 GroupDocs.Signature

将 GroupDocs.Signature 引入项目非常简单——选择你喜欢的构建工具并按以下步骤操作。

### 使用 Maven

在你的 `pom.xml` 文件中添加以下依赖：

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-signature</artifactId>
    <version>23.12</version>
</dependency>
```

添加依赖后，运行 `mvn clean install` 下载库。

### 使用 Gradle

在你的 `build.gradle` 文件中添加以下行：

```gradle
implementation 'com.groupdocs:groupdocs-signature:23.12'
```

然后同步你的 Gradle 项目或运行 `gradle build`。

### 直接下载替代方案

如果不使用构建工具，你可以直接从 [GroupDocs.Signature for Java releases](https://releases.groupdocs.com/signature/java/) 下载 JAR 并手动添加到类路径。（虽然使用 Maven 或 Gradle 能为你省去后续的麻烦。）

### 获取许可证的步骤

GroupDocs.Signature 提供灵活的授权选项：

- **免费试用**：适合测试——立即开始，无需信用卡 [no credit card required](https://releases.groupdocs.com/signature/java/)  
- **临时许可证**：需要更多评估时间？请求 30 天的临时许可证以获得无限制访问  
- **购买**：准备好投入生产后，可从 [GroupDocs Purchase Page](https://purchase.groupdocs.com/buy) 获取永久许可证  

**专业提示：** 从免费试用开始，探索所有功能。如果需要更长的评估时间，临时许可证可去除水印和限制。

## 什么是 Signature 类？

`Signature` 类是 GroupDocs.Signature 库的主要入口。它代表单个文档，并提供加载文件、检测格式以及添加或验证签名的方法。通过封装所有核心功能，它简化了以一致的 API 处理任何受支持文件类型的工作。

在 Java 应用中，你可以这样初始化 GroupDocs.Signature：

```java
import com.groupdocs.signature.Signature;

// Create an instance of Signature class
Signature signature = new Signature("sample.pdf");
```

## 实现指南

下面进入实战。我们将构建一个简单的工具，用于检索所有受支持的文件格式——相当于为你的文档处理流水线创建一个“兼容性检查器”。

### 为什么这很重要

在实现文档处理功能之前，你需要了解库支持哪些文件类型。此实现动态提供这些信息，这意味着：
- 不再硬编码可能过时的文件扩展名列表
- 能轻松根据受支持的格式验证用户上传
- 为在 UI 中构建文件类型过滤器提供快速参考

### 步骤实现

**1. 导入必要的类**

`FileType` 是格式检测的入口——它包含所有受支持文档类型的元数据。方法 `Signature.getSupportedFileTypes()` 返回一个 `FileType` 对象集合，代表库能够处理的每种格式。

```java
import com.groupdocs.signature.domain.documentpreview.FileType;
import java.util.List;
```

**2. 创建检索类**

**2. 创建检索类**

这里是完整实现：

```java
public class GetSupportedFileFormats {
    public static void run() {
        // Retrieve a list of supported file types from the FileType utility.
        List<FileType> supportedFileTypes = FileType.getSupportedFileTypes();

        // Iterate over each FileType object and print its extension to the console.
        for (FileType fileType : supportedFileTypes) {
            System.out.print("\n" + fileType.getExtension());
        }
    }
}
```

这里发生了什么：
- `Signature.getSupportedFileTypes()` 查询库的内部注册表，返回所有受支持格式的完整列表，作为 `FileType` 对象。
- 循环遍历每种格式并输出其扩展名（如 `.pdf`、`.docx`、`.xlsx`）。
- 每个 `FileType` 对象还包含可访问的额外元数据（我们将在下文探讨）。

### 超越基本扩展名

`FileType` 对象提供的不仅仅是扩展名。以下是你还能获取的内容：

```java
for (FileType fileType : supportedFileTypes) {
    System.out.println("Extension: " + fileType.getExtension());
    System.out.println("Format: " + fileType.getFileFormat());
    // Additional properties available depending on version
}
```

## 如何在 Java 中检查文件扩展名？

加载文件名，提取其后缀，并与 `Signature.getSupportedFileTypes()` 返回的缓存列表进行比较。这种两步方法确保你检查的是最新的目录，而不是硬编码的数组。它还能防止伪造的扩展名，因为 GroupDocs.Signature 在进一步处理之前会验证文件头部，确保内容真正匹配声明的类型。

## 什么是 GroupDocs.Signature？

GroupDocs.Signature 是一个 Java 库，使开发者能够在超过 50 种文档格式上添加、验证和管理数字签名。它为 PDF、Office、图像等多种类型提供统一的 API，能够处理诸如加密文件、受密码保护的文档和多页签名等复杂验证场景。该库还提供基于内容的格式检测，帮助防止处理被恶意重命名的文件。

## 为什么使用基于库的检测而不是 Java 内置方法？

基于库的检测会检查实际的文件头部和内部结构，确保内容真正匹配声明的格式。像 `Files.probeContentType` 或简单的字符串后缀检查等内置方法可能会被将恶意可执行文件重命名为 `.pdf` 所欺骗。GroupDocs.Signature 通过在进一步处理之前进行深度内容分析，消除这种风险，为你的应用提供更高的安全保证。

## 何时应该缓存受支持的文件格式？

在应用启动时或首次需要时缓存格式列表，并在 JVM 生命周期内复用该不可变集合。缓存在高吞吐量的 Web 服务中特别有益，因为每个请求否则可能触发反射开销大的库初始化，导致每次调用增加毫秒级延迟。一次性存储列表即可降低 CPU 开销并提升整体响应时间。

## 如何在 Java 中处理不受支持的文件格式？

及早检测不受支持的格式，记录尝试以供审计，并向用户返回列出允许扩展名的明确错误信息。这种做法提升用户体验，减少后端不必要的处理负载，同时为安全团队提供潜在滥用尝试的可视性。

## 完美的使用案例

**1. 构建文档上传验证器**  
当用户向你的应用上传文件时，需要在服务器端验证格式（永远不要仅信任客户端验证）。此方法让你在处理之前检查文件是否在完整的受支持格式列表中。

**2. 创建动态文件类型过滤器**  
构建文件选择器或上传界面？动态生成允许的格式列表，而不是维护一个可能与库功能不同步的静态数组。

**3. 多格式文档处理流水线**  
如果你处理来自各种来源（电子邮件附件、云存储、用户上传）的文档，需要可靠的格式检测将文件路由到相应的处理器。

**4. 与云存储服务集成**  
在与 AWS S3、Google Drive 或 Azure Blob Storage 同步时，先验证文档兼容性再下载和处理文件——可节省带宽和处理时间。

## 什么情况下内置 Java 方法可能足够

对于更简单的场景，Java 的内置方法可能已足够：
- **仅检查文件扩展名**：`file.getName().endsWith(".pdf")`
- **MIME 类型检测**：`Files.probeContentType(path)`
- **基本验证**：当你控制上传来源并信任文件扩展名时

**重要提示：** 内置方法可能被欺骗。将 `malicious.exe` 重命名为 `document.pdf` 能通过扩展名检查，却无法通过正确的验证。GroupDocs.Signature 执行更深入的检查。

## 常见问题与故障排除

### 问题 1：返回空或 null 列表

**症状：** `Signature.getSupportedFileTypes()` 返回空列表或 null。

**原因与解决方案：**  
- **库未正确初始化**——确认已正确添加并同步 Maven/Gradle 依赖。  
- **版本兼容性**——确保使用 23.12 或更高版本（早期版本可能有不同的 API）。  
- **类路径问题**——如果使用手动 JAR 文件，确认已正确加入类路径。

**快速修复：**

```java
List<FileType> formats = FileType.getSupportedFileTypes();
if (formats == null || formats.isEmpty()) {
    System.err.println("Error: No file types loaded. Check library initialization.");
    return;
}
```

### 问题 2：缺少预期的格式

**症状：** 你期望的某种格式未出现在受支持列表中。

**可能原因：**  
- 使用了需要额外插件的专用格式（某些 CAD 或医学影像格式需要单独模块）。  
- 该格式在新版本中才加入——请查看发行说明。  
- 该格式仅支持读取而不支持签名操作（GroupDocs.Signature 主要用于添加签名，并非所有操作对所有格式均等支持）。

**调试方法：**

```java
// Check for specific format
boolean hasPDF = supportedFileTypes.stream()
    .anyMatch(ft -> ft.getExtension().equalsIgnoreCase(".pdf"));
System.out.println("PDF supported: " + hasPDF);
```

### 问题 3：大型格式列表导致性能下降

**症状：** 反复调用 `Signature.getSupportedFileTypes()` 会使应用变慢。

**解决方案：** 缓存结果！此列表在运行时不会改变：

```java
public class FormatCache {
    private static List<FileType> cachedFormats = null;
    
    public static List<FileType> getSupportedFormats() {
        if (cachedFormats == null) {
            cachedFormats = FileType.getSupportedFileTypes();
        }
        return cachedFormats;
    }
}
```

### 问题 4：许可证相关限制

**症状：** 收到评估警告或格式支持受限。

**解决方案：**  
- 在调用任何 GroupDocs 方法之前先应用许可证。  
- 确认许可证文件路径正确。  
- 若使用限时许可证，检查许可证到期日期。

```java
try {
    License license = new License();
    license.setLicense("path/to/GroupDocs.Signature.lic");
} catch (Exception e) {
    System.err.println("License error: " + e.getMessage());
}
```

## 文件格式检测的最佳实践

### 1. 及早验证，快速失败

在处理流水线中尽可能早地检查文件格式：

```java
public boolean validateFileFormat(String filePath) {
    String extension = getFileExtension(filePath);
    List<FileType> supported = FormatCache.getSupportedFormats();
    
    boolean isSupported = supported.stream()
        .anyMatch(ft -> ft.getExtension().equalsIgnoreCase(extension));
    
    if (!isSupported) {
        throw new UnsupportedFormatException(
            "File format " + extension + " is not supported"
        );
    }
    return true;
}
```

### 2. 提供明确的用户反馈

在拒绝文件时，明确告知用户哪些格式是受支持的：

```java
public String getSupportedFormatsMessage() {
    List<FileType> formats = FormatCache.getSupportedFormats();
    String extensions = formats.stream()
        .map(FileType::getExtension)
        .collect(Collectors.joining(", "));
    
    return "Supported formats: " + extensions;
}
```

### 3. 不要仅信任文件扩展名

将 `.exe` 重命名为 `.pdf` 的文件虽然拥有 `.pdf` 扩展名，但并非有效的 PDF。GroupDocs.Signature 验证实际内容，而不仅仅是扩展名——但仍应结合多种方法：

```java
// First check extension (fast)
if (!hasValidExtension(file)) {
    return false;
}

// Then validate with library (more thorough)
try (Signature signature = new Signature(file)) {
    // If initialization succeeds, format is valid
    return true;
} catch (Exception e) {
    return false;
}
```

### 4. 优雅地处理异常

文件验证可能因除不受支持格式之外的多种原因失败：

```java
public ValidationResult validateDocument(String path) {
    try {
        // Your validation logic
        return ValidationResult.success();
    } catch (UnsupportedFormatException e) {
        return ValidationResult.failure("Unsupported format: " + e.getMessage());
    } catch (IOException e) {
        return ValidationResult.failure("File access error: " + e.getMessage());
    } catch (Exception e) {
        return ValidationResult.failure("Unexpected error: " + e.getMessage());
    }
}
```

### 5. 监控格式支持的变化

更新 GroupDocs.Signature 库时，检查发行说明以了解：
- 新增的受支持格式
- 已废弃的格式支持
- 格式检测行为的变化

考虑添加单元测试，以验证预期格式是否受支持：

```java
@Test
public void testEssentialFormatsSupported() {
    List<String> required = Arrays.asList(".pdf", ".docx", ".xlsx");
    List<FileType> supported = FileType.getSupportedFileTypes();
    
    for (String format : required) {
        assertTrue(
            supported.stream().anyMatch(ft -> ft.getExtension().equals(format)),
            format + " should be supported"
        );
    }
}
```

## 性能考虑

优化文件格式检测看似细微，但在处理成千上万的文档或并发上传时至关重要。

### 内存管理

**缓存策略：** 如前所述，缓存受支持的格式列表：

```java
// Good: Load once, reuse many times
private static final List<FileType> SUPPORTED_FORMATS = 
    FileType.getSupportedFileTypes();

// Bad: Loads list every time method is called
public boolean isSupported(String ext) {
    return FileType.getSupportedFileTypes().stream()
        .anyMatch(ft -> ft.getExtension().equals(ext));
}
```

**为何重要：** 加载格式列表涉及反射和库内部初始化。一次性完成可节省 CPU 周期和内存分配。

### 资源使用指南

**针对高并发场景：**  
- 使用线程安全的缓存存储格式列表（上述示例是不可变的，因而线程安全）。  
- 若应用并非始终需要格式检测，可考虑惰性初始化。  
- 处理文档时，及时关闭 `Signature` 对象以释放资源。

```java
try (Signature signature = new Signature(filePath)) {
    // Process document
} // Automatically closed, resources freed
```

### 批量处理优化

如果验证多个文件，考虑并行化：

```java
List<String> files = Arrays.asList("doc1.pdf", "doc2.docx", "doc3.xlsx");

// Process in parallel
files.parallelStream()
    .forEach(file -> {
        if (validateFileFormat(file)) {
            processDocument(file);
        }
    });
```

**注意：** 不要过度并行。如果受 I/O 限制（从磁盘读取），过多线程无益。请测试以找到最佳线程数。

### JVM 调优技巧

针对文档密集型应用：
- 增加堆大小：`-Xmx2g`（根据需求调整）。
- 监控垃圾回收：使用 `-XX:+PrintGCDetails` 识别问题。
- 考虑使用 G1GC 以获得更好的暂停时间：`-XX:+UseG1GC`。

```java
public class DocumentUploadHandler {
    public void handleUpload(MultipartFile file) {
        // Validate format first
        if (!isFormatSupported(file.getOriginalFilename())) {
            throw new InvalidFormatException(
                "Please upload: " + getSupportedFormatsString()
            );
        }
        
        // Process valid document
        processAndStore(file);
    }
    
    private boolean isFormatSupported(String filename) {
        String ext = getExtension(filename);
        return FormatCache.getSupportedFormats().stream()
            .anyMatch(ft -> ft.getExtension().equalsIgnoreCase(ext));
    }
}
```

## 实际应用与集成

让我们看看文件格式检测在实际场景中的重要性。

### 1. 文档管理系统

**场景：** 用户上传需要被索引、处理和存储的文档。

**实现模式：**  

```java
public void syncFromS3(String bucketName) {
    S3Client s3 = S3Client.create();
    ListObjectsV2Request listReq = ListObjectsV2Request.builder()
        .bucket(bucketName)
        .build();
    
    ListObjectsV2Response listing = s3.listObjectsV2(listReq);
    
    for (S3Object object : listing.contents()) {
        if (isFormatSupported(object.key())) {
            // Download and process only supported formats
            downloadAndProcess(bucketName, object.key());
        } else {
            logger.info("Skipping unsupported format: " + object.key());
        }
    }
}
```

### 2. 云存储集成

**场景：** 从 AWS S3 或 Google Drive 同步文档并仅处理受支持的格式。

**为何有用：** 避免下载和尝试处理不受支持的文件，节省带宽和处理时间。

```java
public void routeDocument(String filePath) {
    try (Signature signature = new Signature(filePath)) {
        FileType type = signature.getDocumentInfo().getFileType();
        
        switch (type.getExtension()) {
            case ".pdf":
            case ".docx":
                sendToSignatureWorkflow(filePath);
                break;
            case ".xlsx":
            case ".csv":
                sendToDataExtractionWorkflow(filePath);
                break;
            case ".jpg":
            case ".png":
                sendToOCRWorkflow(filePath);
                break;
            default:
                logger.warn("No workflow defined for: " + type.getExtension());
        }
    }
}
```

### 3. 企业工作流自动化

**场景：** 根据类型将文档路由到不同的处理流水线。

**示例：** PDF 进入签名工作流，电子表格进行数据提取，图像进行 OCR 处理。

```java
@RestController
public class FormatController {
    @GetMapping("/api/supported-formats")
    public ResponseEntity<List<String>> getSupportedFormats() {
        List<String> extensions = FileType.getSupportedFileTypes().stream()
            .map(FileType::getExtension)
            .sorted()
            .collect(Collectors.toList());
        
        return ResponseEntity.ok(extensions);
    }
}
```

### 4. 构建文件类型选择器

**场景：** 创建具有动态格式支持的 UI 组件。

**前端集成示例：**  

```javascript
// Frontend code (for context, not part of Java implementation)
fetch('/api/supported-formats')
    .then(res => res.json())
    .then(formats => {
        fileInput.accept = formats.join(',');
    });
```

你的前端可以使用此配置文件上传组件：

```xml
<version>24.1</version>  <!-- Update to newer version -->
```

## 常见问题

**问：如何在 Maven 中更新我的 GroupDocs.Signature 库版本？**  
答：将 `pom.xml` 中的 `<version>` 标签改为所需版本，然后运行 `mvn clean install`。始终查看 [release notes](https://releases.groupdocs.com/signature/java/) 了解可能的破坏性更改。

**问：即使扩展名错误，GroupDocs.Signature 能检测文件格式吗？**  
答：可以。库执行基于内容的验证，因此将 `.exe` 重命名为 `.pdf` 的文件在处理时会被视为非有效 PDF 而被拒绝。`getSupportedFileTypes()` 仅列出库能处理的格式；仍需尝试打开文件以验证其真实类型。

**问：免费试用和临时许可证有什么区别？**  
答：免费试用可立即使用，但带有评估水印和部分功能限制。临时许可证在 30 天内提供完整功能且无水印，适合在类似生产环境中进行彻底测试。

**问：在应用中应如何处理不受支持的文件格式？**  
答：返回简洁的错误信息，例如 “Unsupported format. Supported extensions are: .pdf, .docx, .xlsx, .png, .jpg.”，并记录此事件以供安全监控，同时考虑在 UI 提示中列出允许的类型。

**问：GroupDocs.Signature 能处理加密或受密码保护的文件吗？**  
答：可以，但在创建 `Signature` 实例时必须提供密码。格式检测本身不需要密码，但后续处理（如添加签名）则需要。

**问：是否有 GroupDocs.Signature 的社区或支持论坛？**  
答：当然！访问 [GroupDocs Forum](https://forum.groupdocs.com/c/signature/) 可参与社区讨论、获取代码示例，并直接得到 GroupDocs 团队的答复。

**问：如何以编程方式仅列出文档类型的扩展名（排除图像）？**  
答：遍历 `FileType` 集合，并通过 `FileType.getCategory() == FileCategory.DOCUMENT` 进行过滤。这样会返回如 `.pdf`、`.docx`、`.xlsx` 等扩展名，同时跳过图像类型。

**问：库升级后，刷新缓存的格式列表的推荐方式是什么？**  
答：重启 JVM 或重新初始化静态缓存变量。由于列表是不可变的，重新启动应用即可保证获取更新后的目录。

## 资源

---  

**文档：**  
- [GroupDocs.Signature for Java Documentation](https://docs.groupdocs.com/signature/java/) – 综合指南和教程  
- [API Reference](https://reference.groupdocs.com/signature/java/) – 完整的 API 文档，包含所有类和方法  

**下载与授权：**  
- [Download Library](https://releases.groupdocs.com/signature/java/) – 最新发布和版本历史  
- [Purchase Licenses](https://purchase.groupdocs.com/buy) – 价格和授权选项  
- [Free Trial](https://releases.groupdocs.com/signature/java/) – 立即开始测试  

**支持与社区：**  
- [GroupDocs Forum](https://forum.groupdocs.com/c/signature/) – 社区讨论和支持  

---  

**最后更新：** 2026-12-21  
**测试环境：** GroupDocs.Signature 23.12 for Java  
**作者：** GroupDocs  

```java
try {
    validateAndProcess(file);
} catch (UnsupportedFormatException e) {
    return ResponseEntity
        .badRequest()
        .body("Unsupported format. Please upload: " + getSupportedFormatsString());
}
```

```java
LoadOptions loadOptions = new LoadOptions();
loadOptions.setPassword("your-password");
Signature signature = new Signature("protected.pdf", loadOptions);
```

## 相关教程

- [在 Java 中向 PDF 添加二维码 - 使用 GroupDocs.Signature 的完整指南](/signature/java/qr-code-signatures/qr-code-signatures-java-groupdocs/)
- [Java 文本签名搜索 - 使用 GroupDocs.Signature 的文档验证完整指南](/signature/java/search-verification/java-text-signature-search-groupdocs-signature/)
- [Java 数字签名 - 证书加载与文档签署完整指南](/signature/java/digital-signatures/digital-signature-loading-signing-groupdocs-java/)