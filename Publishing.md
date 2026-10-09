# Publishing the Wiki

The GitHub Wiki repository was not anonymously readable during preparation; GitHub requested credentials for `https://github.com/coltrack-dev/ParametricCAD.wiki.git`. The documentation is therefore staged locally in this `wiki/` directory.

After authenticating with an account that can write the repository Wiki:

```bash
git clone https://github.com/coltrack-dev/ParametricCAD.wiki.git ParametricCAD.wiki
cp -R wiki/*.md ParametricCAD.wiki/
cp -R wiki/Getting-Started wiki/User-Guide wiki/BIM-and-IFC wiki/Architecture wiki/Developer-Guide wiki/Tutorials ParametricCAD.wiki/
cd ParametricCAD.wiki
git add .
git commit -m "Populate ParametricCAD project wiki"
git push origin master
```

GitHub may use `main` rather than `master` for the Wiki clone; check `git branch --show-current` before pushing. Review links after copying because GitHub Wiki page URLs omit `.md`.
