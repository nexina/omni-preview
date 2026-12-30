# Contributing to Omni Preview

Thanks for helping out.

## Reporting bugs and suggesting features

[Open an issue](https://github.com/nexina/omni-preview/issues). For bugs, include your operating system, the app version, the steps to reproduce and the file type involved. Don't attach files that contain private information.

## Making a change

1. Fork the repository and create a branch from `master`.
2. Set up the project as described in the [README](README.md#getting-started).
3. Make your change, keeping each pull request focused on one thing.
4. Format and check your code:

   ```bash
   dart format lib
   flutter analyze
   ```

   The analyzer currently reports some existing issues; please don't add new ones.
5. Open a pull request that explains what changed and why. Add screenshots for UI changes.

## Adding a file format

Extensions are listed in `lib/core/config/file-type.dart`, and each viewer lives in `lib/features/viewer/presentation/page/`.

By contributing, you agree that your work is licensed under the [MIT License](LICENSE).
