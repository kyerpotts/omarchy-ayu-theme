# TODO(human)

## Publish Theme to GitHub

To make this theme available for others to use:

1. Initialize git repository:
   ```bash
   cd omarchy-ayu-theme
   git init
   ```

2. Add all theme files:
   ```bash
   git add .
   ```

3. Create initial commit:
   ```bash
   git commit -m "Initial commit: Ayu Dark theme for Omarchy"
   ```

4. Create a new repository on GitHub (e.g., `omarchy-ayu-theme`)

5. Add remote and push:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/omarchy-ayu-theme.git
   git branch -M main
   git push -u origin main
   ```

6. Once pushed, update the README.md with your actual GitHub URL

7. Others can then install with:
   ```bash
   omarchy-theme-install https://github.com/YOUR_USERNAME/omarchy-ayu-theme
   ```

---

**Optional Enhancements:**
- Add screenshots to README.md
- Create a LICENSE file (MIT recommended)
- Submit to the awesome-omarchy list: https://github.com/aorumbayev/awesome-omarchy
