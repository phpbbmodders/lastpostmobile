# Last Post on Mobile

[![Tests](https://github.com/phpbbmodders/lastpostmobile/actions/workflows/tests.yml/badge.svg)](https://github.com/phpbbmodders/lastpostmobile/actions/workflows/tests.yml) [![Lint](https://github.com/phpbbmodders/lastpostmobile/actions/workflows/lint.yml/badge.svg)](https://github.com/phpbbmodders/lastpostmobile/actions/workflows/lint.yml)

Shows each forum's last post on the board index and forum lists on small screens, where prosilver hides it.

## Features

- On phones and small tablets, where prosilver hides the Last post column (700px wide and below on phpBB 3.3, 750px on phpBB 4.0), each forum row gets a line under it with the last post's subject, author and time, linking to the post.
- Works on the board index and on subforum lists.
- Nothing changes on wider screens.
- No settings, permissions or database changes.
- Works with prosilver and styles that inherit from it.

## Screenshots

<a href="docs/images/screenshots/lastpostmobile-index-phone.png"><img src="docs/images/screenshots/lastpostmobile-index-phone.png" alt="Two forums on a phone-sized screen, each with a last post line under its name" width="390" height="242"></a>

<a href="docs/images/screenshots/lastpostmobile-subforums-phone.png"><img src="docs/images/screenshots/lastpostmobile-subforums-phone.png" alt="A subforum on a phone-sized screen, with its last post line" width="390" height="132"></a>

More, with captions: [all screenshots](docs/images/screenshots/README.md).

## Requirements

- phpBB 3.3.19 or later (also tested on the phpBB 4.0 development version)
- PHP 7.4 or later

## Installation

1. Download the extension and copy it to `ext/phpbbmodders/lastpostmobile/`, or clone it there:
   ```
   git clone https://github.com/phpbbmodders/lastpostmobile.git ext/phpbbmodders/lastpostmobile/
   ```
2. Enable **Last Post on Mobile** in **ACP → Customise → Manage extensions**.

## Contributing

Contributions are welcome!

- **Bug reports**: [Open an issue](https://github.com/phpbbmodders/lastpostmobile/issues).
- **Everything else** (questions, feature requests, ideas, general discussion): [Use Discussions](https://github.com/orgs/phpbbmodders/discussions), or the [community forum](https://www.phpbbmodders.com/community/).
- Pull requests are welcome for bug fixes or discussed features.

## Acknowledgments

- Idea from [Last Post on Mobile View](https://github.com/XiradornLab/phpbb_lastpostmobile) by Sir Xiradorn, a phpBB 3.1 extension. This is a new extension for phpBB 3.3 and 4.0 and contains none of its code.
- Code, review, and documentation assisted by [Claude](https://www.anthropic.com/claude).

## License

This extension is licensed under the **GNU General Public License v2.0**.

See [license.txt](license.txt) for more information.
