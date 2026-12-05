# OpenCV Lite for Android

A lightweight, optimized OpenCV library for Android applications, built with essential computer vision and image processing modules while maintaining Java/Kotlin compatibility and support for all four Android CPU architectures.

Based on OpenCV 4.12.0, this custom build is designed for developers who need powerful image processing capabilities without including the entire OpenCV SDK in their Android applications.

![OpenCV](https://img.shields.io/badge/OpenCV-4.12.0-5C3EE8)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84)
![Language](https://img.shields.io/badge/Language-Kotlin%20%7C%20Java-7F52FF)
![API](https://img.shields.io/badge/Android%20API-21%2B-green)
![NDK](https://img.shields.io/badge/NDK-r28c-blue)
![License](https://img.shields.io/badge/License-Apache%202.0-blue)

---

## Why OpenCV Lite?

The official OpenCV Android library includes numerous modules that may not be required by applications focused on document scanning, image processing, edge detection, and perspective correction.

OpenCV Lite includes essential modules while excluding unnecessary computer vision components to significantly reduce application size.

### Key Features

- Lightweight Android AAR package
- Java and Kotlin compatibility
- Existing `org.opencv.*` API compatibility for included modules
- Offline image processing
- No internet connection required for OpenCV operations
- Support for all four Android CPU architectures
- No ABI filtering required
- Built with Android NDK r28c
- Automated 16 KB ELF alignment verification
- Easy integration into existing Android projects
- No additional JNI implementation required for supported Java APIs
- Suitable for document scanning and image processing applications

---

## Size Comparison

The following results were measured in an Android document scanning application using the official OpenCV library and this optimized build.

| Architecture | Official OpenCV | OpenCV Lite | Reduction |
|---|---:|---:|---:|
| armeabi-v7a | 15.1 MB | 7.1 MB | ~53% |
| arm64-v8a | 22.9 MB | 10.2 MB | ~55% |
| x86 | 41.5 MB | 12.5 MB | ~70% |

### Real-world APK Size

| Build | APK Size |
|---|---:|
| Original APK | 223.8 MB |
| APK with OpenCV Lite | 131.3 MB |
| Total Reduction | 92.5 MB |
| Percentage Reduction | 41.3% |

The generated OpenCV Lite AAR package is approximately **38 MB**, including all four Android CPU architectures.

> Actual APK size reduction depends on your application's dependencies, build configuration, compression, and target architectures.

---

## Included Modules

| Module | Description |
|---|---|
| core | Matrix operations, mathematical operations, data structures |
| imgproc | Image processing, filtering, contours, transformations |
| imgcodecs | Image encoding and decoding |
| videoio | Video input/output APIs required by Android Java bindings |
| java | Java and Kotlin bindings |
| java_bindings_generator | Java binding generation during compilation |

## Excluded Modules

The following modules are excluded from this lightweight build:

- DNN
- Machine Learning (ML)
- Object Detection
- Features2D
- Calib3D
- Video Analysis
- Photo
- Stitching
- G-API
- Other unnecessary modules

Applications requiring these modules should use the official OpenCV Android library.

---

## Supported Architectures

| Architecture | Support |
|---|---|
| armeabi-v7a | Supported |
| arm64-v8a | Supported |
| x86 | Supported |
| x86_64 | Supported |

All four architectures are included in a single AAR package.

---

## Requirements

- Android Studio
- Android API Level 21 or higher
- Java or Kotlin
- Gradle-based Android project

---

## 📥 Download

Download the latest OpenCV Lite AAR directly from GitHub Releases.

[![Download AAR](https://img.shields.io/badge/Download-OpenCV%20Lite%20AAR-brightgreen?style=for-the-badge&logo=github)](https://github.com/vijay9014/opencv-lite/releases/latest/download/opencv-lite.aar)

- [Latest Release](https://github.com/vijay9014/opencv-lite/releases/latest)
- [All Releases](https://github.com/vijay9014/opencv-lite/releases)

No manual compilation or GitHub Actions build is required.
Simply download the AAR and follow the installation instructions.

---

## Installation

### Step 1: Add the AAR File

Create a `libs` directory inside your Android application's `app` module.

Copy the downloaded `opencv-lite.aar` file into that directory.

```text
YourAndroidProject/
├── app/
│   ├── libs/
│   │   └── opencv-lite.aar
│   ├── src/
│   └── build.gradle.kts
├── build.gradle.kts
└── settings.gradle.kts
```

### Step 2: Add Gradle Dependency

For Kotlin DSL (`build.gradle.kts`):

```kotlin
dependencies {
    implementation(files("libs/opencv-lite.aar"))
}
```

For Groovy (`build.gradle`):

```groovy
dependencies {
    implementation files('libs/opencv-lite.aar')
}
```

### Step 3: Remove Existing OpenCV Dependency

If your project already uses the official OpenCV library, remove that dependency before adding OpenCV Lite.

```kotlin
// Remove the existing dependency
implementation("org.opencv:opencv:4.12.0")
```

If you are using a Gradle Version Catalog:

```kotlin
// Remove
implementation(libs.opencv)

// Add
implementation(files("libs/opencv-lite.aar"))
```

Do not include both libraries simultaneously, as this may cause duplicate classes and native library conflicts.

### Step 4: Sync Project

Sync your Gradle project, clean the project, and rebuild your application.

---

## Initialize OpenCV

OpenCV must be initialized before using its native APIs.

### Kotlin

```kotlin
import android.util.Log
import org.opencv.android.OpenCVLoader

if (OpenCVLoader.initLocal()) {
    Log.d("OpenCV", "OpenCV Lite initialized successfully")
} else {
    Log.e("OpenCV", "OpenCV initialization failed")
}
```

### Java

```java
import android.util.Log;
import org.opencv.android.OpenCVLoader;

if (OpenCVLoader.initLocal()) {
    Log.d("OpenCV", "OpenCV Lite initialized successfully");
} else {
    Log.e("OpenCV", "OpenCV initialization failed");
}
```

Initialize OpenCV once before performing image processing operations.

---

## Usage Examples

### Bitmap to Grayscale

```kotlin
import android.graphics.Bitmap
import org.opencv.android.Utils
import org.opencv.core.Mat
import org.opencv.imgproc.Imgproc

fun toGrayscale(bitmap: Bitmap): Bitmap {
    val src = Mat()
    val dst = Mat()

    return try {
        Utils.bitmapToMat(bitmap, src)
        Imgproc.cvtColor(src, dst, Imgproc.COLOR_RGBA2GRAY)
        Bitmap.createBitmap(dst.cols(), dst.rows(), Bitmap.Config.ARGB_8888).also { Utils.matToBitmap(dst, it) }
    } finally {
        src.release()
        dst.release()
    }
}
```

### Canny Edge Detection

```kotlin
fun detectEdges(bitmap: Bitmap): Bitmap {
    val src = Mat()
    val gray = Mat()
    val edges = Mat()

    return try {
        Utils.bitmapToMat(bitmap, src)
        Imgproc.cvtColor(src, gray, Imgproc.COLOR_RGBA2GRAY)
        Imgproc.GaussianBlur(gray, gray, org.opencv.core.Size(5.0, 5.0), 0.0)
        Imgproc.Canny(gray, edges, 50.0, 150.0)
        Bitmap.createBitmap(edges.cols(), edges.rows(), Bitmap.Config.ARGB_8888).also { Utils.matToBitmap(edges, it) }
    } finally {
        src.release()
        gray.release()
        edges.release()
    }
}
```

### Perspective Transformation

```kotlin
import org.opencv.core.MatOfPoint2f
import org.opencv.core.Point
import org.opencv.core.Size

fun transformPerspective(bitmap: Bitmap, corners: Array<Point>, width: Int, height: Int): Bitmap {
    require(corners.size == 4 && width > 1 && height > 1)

    val src = Mat()
    val dst = Mat()
    val srcPoints = MatOfPoint2f(*corners)
    val dstPoints = MatOfPoint2f(Point(0.0, 0.0), Point(width - 1.0, 0.0), Point(width - 1.0, height - 1.0), Point(0.0, height - 1.0))
    val matrix = Imgproc.getPerspectiveTransform(srcPoints, dstPoints)

    return try {
        Utils.bitmapToMat(bitmap, src)
        Imgproc.warpPerspective(src, dst, matrix, Size(width.toDouble(), height.toDouble()), Imgproc.INTER_CUBIC)
        Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888).also { Utils.matToBitmap(dst, it) }
    } finally {
        src.release()
        dst.release()
        srcPoints.release()
        dstPoints.release()
        matrix.release()
    }
}
```

Provide the four corners in the following order:

1. Top Left
2. Top Right
3. Bottom Right
4. Bottom Left

---

## Supported Operations

### Image Processing

- Bitmap to Mat conversion
- Mat to Bitmap conversion
- Image resizing
- Image rotation
- Color space conversion
- Grayscale conversion
- Gaussian Blur
- Median Blur
- Bilateral Filter
- Image thresholding
- Adaptive thresholding
- Histogram processing
- CLAHE
- Image normalization
- Morphological operations
- Erosion and dilation

### Edge and Contour Detection

- Canny Edge Detection
- Sobel Gradient
- Laplacian
- Hough Line Detection
- Contour Detection
- Contour Area
- Polygon Approximation
- Convex Hull
- Minimum Area Rectangle
- Subpixel Corner Refinement

### Geometric Transformations

- Perspective Transformation
- Affine Transformation
- Image Warping
- Image Cropping
- Image Scaling
- Document Deskewing

---

## Recommended Use Cases

OpenCV Lite is particularly suitable for:

- Document Scanner Applications
- Smart Printer Applications
- PDF Scanner Applications
- Receipt Scanner Applications
- Passport and ID Card Applications
- Image Editing Applications
- Automatic Document Edge Detection
- Perspective Correction
- Image Enhancement
- OCR Image Preprocessing
- Barcode Image Preprocessing
- Camera-based Image Processing
- Black and White Document Filters
- Image Cropping and Deskewing

OpenCV Lite does not include a ready-made document scanner, OCR engine, barcode decoder, or AI detection model. These features must be implemented separately using the available image processing APIs or additional libraries.

---

## 16 KB Page Size Support

This library is compiled using Android NDK r28c.

The GitHub Actions workflow automatically checks the ELF LOAD segment alignment of the generated 64-bit native libraries.

- arm64-v8a alignment verification
- x86_64 alignment verification
- Native library availability verification
- AAR integrity verification

Applications integrating this library must also verify their final APK or AAB packaging alignment and the compatibility of all other native dependencies.

---

## Build From Source

This repository includes an automated GitHub Actions workflow for generating the lightweight OpenCV AAR.

### Build Configuration

| Component | Version |
|---|---|
| OpenCV | 4.12.0 |
| Android NDK | 28.2.13676358 |
| Java | 17 |
| CMake | 3.22.1 |
| Build Environment | Ubuntu 24.04 |
| Minimum Android API | 21 |
| AAR Compile SDK | 34 |
| Build Type | Release |

### Build Instructions

1. Fork this repository.
2. Open the Actions tab.
3. Enable GitHub Actions if required.
4. Select **Build OpenCV Lite**.
5. Click **Run workflow**.
6. Select the main branch.
7. Start the workflow.
8. Download the generated AAR from the Artifacts section after a successful build.

### Build Workflow

The automated workflow performs the following operations:

- Android SDK setup
- SDK license acceptance
- NDK and CMake installation
- OpenCV source code download
- Maven repository configuration
- Gradle dependency caching
- Compilation of selected OpenCV modules
- Compilation for all four CPU architectures
- Java binding generation
- Android AAR generation
- Native library verification
- Java class verification
- 16 KB ELF alignment verification
- Artifact upload

No local OpenCV compilation environment is required when using GitHub Actions.

---

## Compatibility

OpenCV Lite maintains the standard OpenCV package structure for included APIs.

```kotlin
import org.opencv.android.OpenCVLoader
import org.opencv.android.Utils
import org.opencv.core.Core
import org.opencv.core.Mat
import org.opencv.core.Point
import org.opencv.core.Size
import org.opencv.imgproc.Imgproc
```

Existing applications using the included modules can generally migrate without rewriting their OpenCV processing code.

---

## Performance Considerations

To reduce library size, this build excludes several optional acceleration components, including:

- Intel IPP
- Intel TBB
- KleidiCV

Processing performance may differ from the official OpenCV library depending on the device and operation.

Developers should benchmark their application's image processing workloads before production deployment.

---

## Limitations

- Only selected OpenCV modules are included.
- DNN and other excluded modules are unavailable.
- AI-based detection and recognition require separate libraries.
- Some camera and video features may depend on the available Android backends.
- Performance may differ from the official OpenCV build.
- Compatibility with every Android device is not guaranteed without device testing.
- This project is independently maintained and is not an official OpenCV distribution.

---

## Troubleshooting

### UnsatisfiedLinkError

Ensure that:

- OpenCV has been initialized successfully.
- The AAR is correctly included in the project.
- The required native library is packaged for the device architecture.
- The official OpenCV dependency has been removed.

### Duplicate Class Error

Remove any existing OpenCV Maven or AAR dependency.

Only one OpenCV implementation should be included in the application.

### Missing OpenCV Class

The requested class may belong to an excluded module.

Use the official OpenCV library or modify the build workflow to include the required module.

### Application Size Is Still Large

Analyze the APK using Android Studio's APK Analyzer.

For Google Play distribution, use Android App Bundles (AAB) to enable device-specific native library delivery.

---

## Contributing

Contributions, bug reports, and suggestions are welcome.

If you encounter an issue, please include:

- Android version
- Device architecture
- OpenCV Lite version
- Relevant Kotlin or Java code
- Complete error logs
- Steps to reproduce the issue

Please ensure that changes preserve Java/Kotlin compatibility and support for the four Android CPU architectures.

---

## License

OpenCV is licensed under the Apache License, Version 2.0.

This project is a customized build of OpenCV and remains subject to the applicable upstream licenses.

Third-party components included in the generated library may have their own license requirements.

- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- [OpenCV License](https://github.com/opencv/opencv/blob/4.12.0/LICENSE)

---

## Credits

This project is based on the official OpenCV library.

- [Official OpenCV Repository](https://github.com/opencv/opencv)
- [OpenCV Website](https://opencv.org)
- [OpenCV Documentation](https://docs.opencv.org/4.x/)
- [Official Android Custom Build Guide](https://github.com/opencv/opencv/wiki/Custom-OpenCV-Android-SDK-and-AAR-package-build)

All credit for the original computer vision algorithms and OpenCV APIs belongs to the OpenCV project and its contributors.

---

## Support

If this project helps reduce your Android application size, consider giving the repository a star.

Your support helps other Android developers discover this lightweight OpenCV build.

---

**OpenCV Lite for Android — Powerful Image Processing, Smaller Applications.**
