# Frequently Asked Questions

## What happens to my project if I choose not to do anything?

When we finalize the migration, automated installers will no longer find the files which were hosted externally and users may find their installs start to fail. Your project will still be registered with PyPI and you will still own it.

## My project is no longer self hosted and I have uploaded sdists and wheels for each release, why am I still getting a warning?

There may still be a few left over files that are not hosted on PyPI. You'll need to look at the contents of your email to see which files those are. If you're happy losing access to all of those files, you can opt-in to the new behavior earlier by:

1. Log into PyPI.
2. Browse to ``https://pypi.python.org/pypi/<yourproject>/``` and click on the "URLs" tab near the top.
3. Select the option that says "Only allow files hosted on PyPI." and hit "Change".