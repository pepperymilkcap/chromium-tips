# Chromium Tips

## How to use your own Git repository with `fetch chromium`

### Step-by-step Instructions

1. **Run `fetch chromium` (first time setup)**  
   This sets up the `.gclient` file and the initial folder structure.
   ```sh
   fetch chromium
   ```
   After this, you’ll have:
   - A `.gclient` file in your working directory.
   - A `src/` folder containing the official Chromium source.

2. **Edit `.gclient` to use your fork**  
   Open the `.gclient` file in your working directory.  
   Find the block like this:
   ```python
   solutions = [
     {
       "name": "src",
       "url": "https://chromium.googlesource.com/chromium/src.git",
       ...
     },
   ]
   ```
   Change `"url"` to your fork’s git URL, for example:
   ```python
   solutions = [
     {
       "name": "src",
       "url": "https://github.com/yourgithubusername/chromium.git",
       ...
     },
   ]
   ```

3. **(Optional) Clean up the existing `src/` directory**  
   If you want to use only your fork’s code and avoid conflicts, you can delete the existing `src/` directory:
   ```sh
   rm -rf src
   ```

4. **Run `gclient sync`**  
   This will now sync your fork instead of the official Chromium repo.
   ```sh
   gclient sync
   ```

---

### Summary Table

| Step                    | Action                                                   |
|-------------------------|----------------------------------------------------------|
| 1. fetch chromium       | Sets up .gclient and initial src/ directory              |
| 2. Edit .gclient        | Change `"url"` to your fork’s git URL                    |
| 3. Remove src/ (optional) | Clean any old code, if desired                          |
| 4. gclient sync         | Pulls code from your fork                                |

---

You only need to update the `.gclient` file’s `url` to use your git repo.
