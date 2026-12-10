# Squid AI — `squid-frontend` — README (OCR des captures)

> **Source :** 5 captures d'écran de GitLab, chemin visible : `AIFactory / Projects / SQUID AI / squid-frontend`.  
> **Méthode :** transcription du texte visible en anglais, sans compléter les parties absentes. Les passages identiques entre captures sont fusionnés.  
> **Marquage :** `[truncated in screenshot]` désigne une ligne ou un passage qui sort du cadre ; `[not visible]` indique un contenu non présent dans les captures.

---

## 1. Project-specific README — NPM setup

Before installing any packages, NPM must be configured to use the internal Artifactory registry and the CA-CIB proxy.

### 1. Create the `NpmTemplate.npmrc` file in `My_IT_Applications`

```ini
registry=https://registry.saas.cagip.group.gca/artifactory/api/npm/npm-remote/
init.author.name={UserFullName}
init.author.email={UserEmail}
email={UserEmail}
always-auth=true
strict-ssl=false
registry.saas.cagip.group.gca/artifactory/api/npm/npm-remote/:_auth={CertificateToken}
proxy=http://proxy-intra.par.emea.cib:8080/
noproxy=registry.saas.cagip.group.gca
https-proxy=http://proxy-intra.par.emea.cib:8080/
@inside-design:registry=https://registry.saas.cagip.group.gca/artifactory/api/npm/cacib-idc-npm-staging... [truncated in screenshot]
@insidedesign:registry=https://registry.saas.cagip.group.gca/artifactory/api/npm/cacib-idc-npm-stable-i... [truncated in screenshot]
cafile=C:\Users\{UserName}\ca-bundle.crt
```

> If the `proxy-intra` proxy does not work, try `http://proxy-fr.par.emea.cib:8080/` instead.

**OCR note:** The two scoped registry URLs are cut off horizontally in the screenshot. The configuration above is a transcription, **not** a copy-paste-ready `.npmrc` file.

### 2. Create and run the `ConfigureNpm.ps1` script

Visible beginning of the PowerShell code:

```powershell
function ReplaceTextInFile
(
    $FilePath,
    $OldText,
    $NewText
) {
    Write-Output ("Replacing text '" + $OldText + "' by '" + $NewText + "' in file '" + $FilePath + "' ... [truncated in screenshot]")
    $fileContent = [IO.File]::ReadAllText($FilePath)
    $fileContent = ($fileContent -Replace $OldText, $NewText)
    Set-Content -Path $FilePath -Value $fileContent -NoNewline
}

$currentScriptDirectory = Split-Path -Path $MyInvocation.MyCommand.Definition -Parent

#cd $env:USERPROFILE
```

> **OCR note:** The displayed `Write-Output` line extends beyond the screenshot. Its ending is not recoverable from the provided image. The remainder of the PowerShell script is not visible.

Create the `ConfigureNpm.ps1` file in the same folder as `NpmTemplate.npmrc` (see full content on the wiki above), then run it using **"Run with Administrative Privileges (Audited)"**.

The script will:

- Prompt for your Windows password to generate a Base64 authentication token
- Download the `ca-bundle.crt` certificate
- Generate the `%USERPROFILE%\.npmrc` file with your credentials

### 3. Verification

After the script completes:

- Check the content of `%USERPROFILE%\.npmrc`
- Verify that `cert.txt` does not exist (`cert.64.txt` is expected)
- Test with `npm install` inside the `SquidAIFrontend` folder

## 2. Project-specific README — Run the frontend

### Install and run

```bash
cd SquidAIFrontend
npm install
npm start
```

The app runs on:

- `http://localhost:4200`

### Local authentication bootstrap (using DEV session)

When developing locally, you can reuse an authenticated DEV session to start working quickly.

DEV environment used for sign-in:

- `https://squid-ai-dev.hors-prod.caas.cib.gca`

#### Steps

1. Open `https://squid-ai-dev.hors-prod.caas.cib.gca` in your browser and sign in.
2. Open browser DevTools on the DEV page.
3. Go to Application (or Storage) -> Local Storage.
4. Copy these keys and values from DEV local storage:
   - `id_token`
   - `id_token_expiration`
   - `user`
5. Open `http://localhost:4200/`.
6. Open DevTools on localhost -> Local Storage.
7. Paste the same 3 keys with the copied values:
   - `id_token`
   - `id_token_expiration`
   - `user`
8. Refresh localhost and start developing your feature.

#### Important notes

- Use only DEV values. Do not use PROD credentials or tokens.
- Tokens expire. If you are logged out locally, repeat the copy process.
- Keep tokens private and never commit them into source code or screenshots.

### Where to change local env values

Update local runtime values in:

- `SquidAIFrontend/public/assets/env.js`

Typical fields:

- `uSignApiAuthorizeUrl`
- `uSignApiTokenUrl`
- `uSignRedirectUri`
- `squidChatServiceApi`
- `squidGatewayApi`

---

## 3. Generic GitLab README template also visible

> The following sections are generic GitLab README guidance present below the project-specific instructions, **not confirmed technical documentation of the Squid AI frontend**.

### Add your files

- [ ] Create or upload files
- [ ] Add files using the command line or push an existing Git repository with the following command:

```bash
cd existing_repo
git remote add origin https://scm.saas.cagip.group.gca/grc-cacib/aifactory/projects/squid-ai/squid-front... [truncated in screenshot]
git branch -M main
git push -uf origin main
```

### Integrate with your tools

- [ ] Set up project integrations

### Collaborate with your team

- [ ] Invite team members and collaborators
- [ ] Create a new merge request
- [ ] Automatically close issues from merge requests
- [ ] Enable merge request approvals
- [ ] Set auto-merge

**[The intervening template sections are not visible in the provided screenshots.]**

### Badges

On some READMEs, you may see small images that convey metadata, such as whether or not all the tests are passing for the project. You can use Shields to add some to your README. Many services also have instructions for adding a badge.

### Visuals

Depending on what you are making, it can be a good idea to include screenshots or even a video (you'll frequently see GIFs rather than actual videos). Tools like ttygif can help, but check out Asciinema for a more sophisticated method.

### Installation

Within a particular ecosystem, there may be a common way of installing things, such as using Yarn, NuGet, or Homebrew. However, consider the possibility that whoever is reading your README is a novice and would like more guidance. Listing specific steps helps remove ambiguity and gets people to using your project as quickly as possible. If it only runs in a specific context like a particular programming language version or operating system or has dependencies that have to be installed manually, also add a Requirements subsection.

### Usage

Use examples liberally, and show the expected output if you can. It's helpful to have inline the smallest example of usage that you can demonstrate, while providing links to more sophisticated examples if they are too long to reasonably include in the README.

### Support

Tell people where they can go to for help. It can be any combination of an issue tracker, a chat room, an email address, etc.

### Roadmap

If you have ideas for releases in the future, it is a good idea to list them in the README.

### Contributing

State if you are open to contributions and what your requirements are for accepting them.

For people who want to make changes to your project, it's helpful to have some documentation on how to get started. Perhaps there is a script that they should run or some environment variables that they need to set. Make these steps explicit. These instructions could also be useful to your future self.

You can also document commands to lint the code or run tests. These steps help to ensure high code quality and reduce the likelihood ... **[continuation cut off in screenshot]**

---

## Notes on completeness

- This is an OCR of **5 screenshots**, not a direct export of the original README.
- Repeated passages (local auth steps) are included only once.
- The npm configuration and PowerShell code are partly clipped; do **not** use those snippets as complete executable setup instructions.
- The provided screenshots do **not** show the frontend's repository file tree, its framework/package versions, or its GitLab CI/CD configuration.
- No authentication tokens, passwords, or secret values appeared in these screenshots; the README discusses *names* of stored authentication fields and a credential template.
