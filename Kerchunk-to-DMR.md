
![KER2DMR](https://user-images.githubusercontent.com/4994401/209191638-4b8b20b6-5d6a-4091-bc73-022795b04168.png)

# File Reference

What if there's no `.zarray` in file?

## Conversion Algorithm
* If `.zarray` is available, use the reference file name for `<Dataset>`.
Otherwsie, use the JSON file name for `<Dataset>`.

# Group

Both do not have the notion of root group.

## Conversion Algorithm
* For each .zgroup, split by '/' character and build XML tree.

# Dataset

# Attribute
