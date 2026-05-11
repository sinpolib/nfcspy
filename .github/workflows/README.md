# GitHub Actions Workflow for NFCspy APK Build

## Overview

This workflow automatically builds the NFCspy Android application into an APK file whenever you push code to the `master` or `main` branch.

## What It Does

1. **Checks out your code** from the repository
2. **Sets up Java 11** (required for Android development)
3. **Converts the legacy Android project to Gradle format** (automatically creates necessary Gradle files)
4. **Builds the APK** in both debug and release modes
5. **Uploads the APK** as artifacts for easy download
6. **Creates releases** when you tag a commit

## Trigger Events

The workflow runs automatically on:
- **Push to master/main branch**
- **Pull requests** to master/main branch
- **Manual trigger** (workflow_dispatch)

## Download Your APK

### Option 1: From GitHub Actions (Easiest)
1. Go to your repository: https://github.com/g154xx/nfcspy
2. Click on the **Actions** tab
3. Click on the latest workflow run
4. Scroll down to **Artifacts** section
5. Download `nfcspy-apk.zip`
6. Extract and find your APK files:
   - `app-debug.apk` - for testing/development
   - `app-release.apk` - for production

### Option 2: Using GitHub CLI
```bash
gh run list --repo g154xx/nfcspy
gh run download <run-id> --repo g154xx/nfcspy
```

### Option 3: Create a Release
Tag your commits to automatically create releases with APK downloads:
```bash
git tag v1.0.1
git push origin v1.0.1
```

## File Structure

The workflow expects your project to have:
```
.
├── AndroidManifest.xml
├── src/                  # Java source files
├── res/                  # Resources (layouts, strings, etc.)
├── assets/              # Static assets
└── .github/workflows/   # GitHub Actions configuration
```

## Troubleshooting

### APK Build Fails
- Check the workflow logs in the Actions tab
- Ensure all Java source files are in the `src/` directory
- Make sure `AndroidManifest.xml` is in the project root

### Missing Dependencies
If you have external libraries, update `app/build.gradle` in the workflow to include:
```gradle
dependencies {
    implementation 'group:artifact:version'
}
```

### ProGuard Errors
The workflow includes basic ProGuard rules. If you encounter issues, disable minification:
```gradle
release {
    minifyEnabled false
}
```

## Next Steps

1. Merge this branch to master using a pull request
2. Push code to master
3. Check the Actions tab for builds
4. Download your APK from the Artifacts section

## Support

For issues with the workflow, check:
- GitHub Actions documentation: https://docs.github.com/en/actions
- Android Gradle plugin docs: https://developer.android.com/build
