# Photon Lab · C. elegans neural stimulation

**All the website code is in `index.html`.** This folder contains a working STEM Fest simulator. You can edit the file without installing Node.js, npm or Firebase.

## Run the website

1. Extract the ZIP on your computer.
2. Open VS Code and select **File → Open Folder**. Choose the folder containing `index.html`.
3. Click **index.html** in the Explorer panel to see the code.
4. Right-click it and select **Reveal in File Explorer** on Windows. Double-click `index.html` there to open it in your browser. If you already have the Live Server extension, you can instead right-click the file in VS Code and select **Open with Live Server**.
5. Select **Auto demo** to watch A, B, both, then laser off. Stop the demo to change the settings yourself.

## Try your first change

Press **Ctrl+F** in VS Code. Search for `STEM FEST` and replace that text with your school or event name. Press **Ctrl+S**, then refresh the browser. Keep the filename `index.html`.

| Find this in the code | What you can edit |
| --- | --- |
| `<title>` and `<h1>` | Tab title and main heading |
| `:root` | Page colours |
| `function model(` | Heater, message rate and optical power calculations |
| `function drawNeural(` | Worm and neuron drawing |
| `const NEURON_STEP_MS` | Time for each demo scene. Try 8000 for eight seconds. |
| `const DEFAULT_READINGS` | Starting path length, required power, bits and seconds |
| `function describe(` | Explanations under the simulator |
| `const cacheKey` | Local experiment history and optional cloud saving |

Keep the existing HTML IDs when you change the text. The buttons use these IDs.

## Publish with GitHub and Vercel

1. Visit [GitHub](https://github.com/new) and create a repository named `photon-lab`.
2. Upload **index.html** from the extracted folder. In an empty repository, choose **uploading an existing file**. In an existing repository, select **Add file → Upload files**. Commit your change. Check that `index.html` appears at the top level of the repository.
3. Visit [Vercel](https://vercel.com/new), connect GitHub, then import your `photon-lab` repository.
4. Keep the root directory at the repository root. Choose **Other** for the framework if asked. The build command can stay empty. Click **Deploy**.
5. Open the project's production address ending in `.vercel.app`. Test it in a private browser window before sharing it with students.

## Update the same website

If you started by uploading the file on GitHub, you can upload the edited `index.html` to the same place in the same repository and commit again. With a connected Git repository, Vercel normally updates the production address after each successful deployment from the production branch, usually `main`. Share that address with students.

If you prefer to use Git in VS Code, clone your repository once with **Git: Clone** in the Command Palette. Open that cloned folder for future edits. After saving, review your changes in **Source Control**, stage the files, commit and push. Avoid editing a second copy in Downloads.

## What the simulator shows

The MZI routes simulated light to two fictional groups in a drawing of a worm. The glow illustrates where light arrives. The readings use a classroom model of the heater and light loss. The data rate uses a chosen message size and transfer time. No live organism or physical chip is connected.

At the initial path length, **A only** gives 10 mW to A, **B only** gives 10 mW to B, and **50 / 50** gives 5 mW to each. At 1,000 bits in 2 seconds the rate should read 500 bit/s.

**Firebase is optional.** The app starts in local mode and includes no account credentials. Use **Saved runs → Download CSV** to keep a copy of your results before switching between a local file and a website. Different addresses have separate browser storage. Keep passwords, private keys and hosting claim links out of your repository.

[GitHub uploads](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) · [Static site settings](https://vercel.com/docs/builds/configure-a-build) · [Automatic deployments](https://vercel.com/docs/git/vercel-for-github)
