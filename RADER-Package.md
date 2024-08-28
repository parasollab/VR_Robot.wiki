The generic components for interacting with a virtual robot live in the [RADER repo](https://github.com/parasollab/RADER). This is a submodule that gets imported into this project when you run

```bash
git submodule update --init
```

If you change files in this project outside of the RADER package, you can commit and push them as usual. If you make changes inside of the RADER repo, push them from that directory.

```bash
cd Packages/RADER
git add .
git commit -m "example message"
git push
```

You can run `git submodule update` to update your version of the RADER package with the latest changes.