# 1. Setup

## Step 1: Get access to the repo

1. Send Katie your GitHub username.
2. Accept the invitation email from GitHub.
3. Open https://github.com/qsc-katie-chester/ado-agent-tools. If you see files, you are in. A "404" means you are not invited yet or are signed in to the wrong account. If GitHub asks you to authorize SSO, click **Authorize**.

## Step 2: Download and add the repository in the GitHub Copilot app
1. Go to the Microsoft Store app and download the **GitHub Copilot**.
2. Open PowerShell and input: `winget install --id Git.Git -e`. This will install Git.
3. Then also run: `git clone https://github.com/qsc-katie-chester/ado-agent-tools.git`

## Step 3: Open the repository and pick an agent

No install step is needed. The agents, skills and instructions live in the repo's `.github` folder, which the GitHub Copilot app finds automatically.

1. In the GitHub Copilot app, open the repo you cloned in step 2 and start a new session.
2. In the agent picker choose **GTM Agent** or **BPE Agent**. In a new chat type `/` and look for `/gtm-help` or `/bpe-help`.

To install the agents for use in other projects, run this from the repo folder after pulling the latest changes:

```
powershell -ExecutionPolicy Bypass -File .\scripts\update.ps1
```

This safely fast-forwards the current branch (only when the working tree is clean), validates the configuration, and copies `.github/agents`, `.github/skills`, and `.github/instructions` to `C:\Users\<you>\.copilot\`. Use `main` (or the branch that receives the merged updates). Restart Copilot and start a new session; an already-open session does not reload its instructions. For an offline/local copy without pulling, use `powershell -ExecutionPolicy Bypass -File .\scripts\install.ps1`.

## Step 4: Connect your systems (MCP servers)

Agents look for these exact server names. Use them when you add each server in the app (**Customize > Installed**).

| Name | System | Required? |
|---|---|---|
| `azure-devops` | Azure DevOps | Yes |
| `atlassian` | Confluence / Jira | Yes for BPE agents |
| `salesforce` | Salesforce (read-only); see setup below | Yes for change impact and process docs |
| `miro`, `figma` | Diagrams | Optional |

Sign in to each with your own work account. Ask Katie for the production Salesforce alias; never test in production.

[PLACEHOLDER: Katie adds the approved install link or command for each server.]

### Connecting Salesforce (`salesforce`)

This is Salesforce's official connector. It lets the agent read Salesforce using your own login. You do this once, and it takes about 15 minutes. You copy and paste every command; you do not need to understand them.

**How to paste a command:** open PowerShell (press the Windows key, type `PowerShell`, press Enter). Copy a command from this page, right-click inside the PowerShell window to paste it, then press Enter. Wait until the cursor comes back before the next step.

**Part A: Install two programs**

1. Paste this and press Enter. If Windows asks "Do you want to allow this app to make changes?", click **Yes**.
   ```
   winget install --id OpenJS.NodeJS.LTS -e
   ```
2. **Close PowerShell and open it again.** This is required.
3. Paste this and press Enter. It can take a few minutes and print a lot of text; that is normal.
   ```
   npm install -g @salesforce/cli
   ```

**Part B: Log in to Salesforce**

4. Paste this and press Enter. Your web browser opens a Salesforce login page. Sign in with your work account and click **Allow**. When the browser says you can close the window, return to PowerShell.
   ```
   sf org login web --alias QA --instance-url https://qsc--qa.sandbox.my.salesforce.com
   ```
No luck? Go to the **Troubleshooting section** at the bottom of this page.

5. Repeat step 4 for each other org you were told to use. Change the word after `--alias` and the web address. For production, ask Katie first:
   ```
   sf org login web --alias PROD --instance-url https://qsc.my.salesforce.com
   ```
6. Check it worked: paste `sf org list` and press Enter. Every org you logged in to should appear in the list.

**Part C: Add the connector in the app**

7. Open the GitHub Copilot app and go to **Customize > Installed** tab.
8. Click **+ Add server** button **> + Add custom server**. 
9. Input the following, then click **Save**:
   - Server Name: `sf-mcp-server`
   - Server Type: `Local`
   - Command: `npx`
   - Arguments: `-y @salesforce/mcp --orgs qa,PROD --toolsets orgs,metadata,data --tools run_soql_query`
   - (Tip: In `qa,PROD`, use the same names you chose after `--alias` in Part B, separated by commas with no spaces. Leave out any org you did not log in to.)
9. Fully close the GitHub Copilot app and open it again.

**Part D: Check it works**

10. In a new chat, type: `List my Salesforce orgs`. You should see the names from Part B. If you do, you are done. If not, please see the **Troubleshooting section** below.

**Rules**
- Agents only read Salesforce. Never ask one to deploy or change anything.
- Never test in production. Use QA unless Katie tells you otherwise.

## Step 5: First run

Type `/bpe-help`. You see a table of jobs and the agent for each. Nothing is read or changed. To use an agent, pick it in the agent picker, then type a normal sentence such as `Check PBI 12345`.

**A good answer** cites sources, labels each statement **Confirmed**, **Conflicting**, **Inferred** or **Gap**, and shows a preview before any change. If it does not, stop and tell the facilitator.

## Updating later

Ask Copilot in the repo: "pull the latest changes" (or run `git pull`), then start a new session. If you used the optional install script, run it again.

## Troubleshooting

**If something goes wrong**
- If Salesforce won't connect, see below for troubleshooting steps.
- "winget" or "npm" is not recognized: close PowerShell, open it again, and retry. If it still fails, ask Katie.
- An org is missing from the chat: repeat Part B for it and check its name is in the app configuration (step 8).
- It stops working weeks later: your Salesforce login expired. Repeat step 4 for that org, then restart the app.

### Problem: Salesforce won't connect
**Do this if any of these happen:**
- Salesforce login fails or says authentication failed.
- You logged in, but the org doesn't show as connected in `sf org list`.
- The chat says it can't connect to or sign in to Salesforce.
**Why:** Our company security tool blocks Salesforce tools from trusting the website. This fixes that.

**Fix (about 2 minutes):**
1. Open PowerShell.
2. Copy the whole box below, paste it, and press Enter.
```
$h='qsc--qa.sandbox.my.salesforce.com'
$c=New-Object Net.Sockets.TcpClient($h,443)
$s=New-Object Net.Security.SslStream($c.GetStream(),$false,({$true}))
$s.AuthenticateAsClient($h)
$leaf=New-Object Security.Cryptography.X509Certificates.X509Certificate2($s.RemoteCertificate)
$ch=New-Object Security.Cryptography.X509Certificates.X509Chain
$ch.ChainPolicy.RevocationMode='NoCheck'
[void]$ch.Build($leaf)
$dir="$env:USERPROFILE\certs"; New-Item -ItemType Directory -Force $dir | Out-Null
$pem=""
foreach($e in ($ch.ChainElements | Select-Object -Skip 1)){
 $b=[Convert]::ToBase64String($e.Certificate.RawData,'InsertLineBreaks')
 $pem+="-----BEGIN CERTIFICATE-----`n$b`n-----END CERTIFICATE-----`n"
}
[IO.File]::WriteAllText("$dir\netskope-ca.pem",$pem)
[Environment]::SetEnvironmentVariable('NODE_EXTRA_CA_CERTS',"$dir\netskope-ca.pem",'User')
```
3. If this worked, then nothing will appear.
4. Close PowerShell and the GitHub Copilot app completely.
5. Open the GitHub Copilot app again.
6. 6. Go back to Part B and try logging in to Salesforce QA again.
7. **Still not working?** Ask AI to help you. Do these three things:
   - Take a screenshot of the error. If there are several error messages, take a screenshot of each.
   - Run `sf org list` in PowerShell and take a screenshot of the result.
   - Open a new AI chat, attach the screenshots, and paste the prompt below. Replace the text in [brackets].

```
I'm a non-technical user at QSC setting up a Salesforce connection for the Copilot app by following a company setup guide. I need step-by-step help in plain English, one step at a time. I use Windows and PowerShell.

What I'm trying to do: log in to the Salesforce QA sandbox with the Salesforce CLI (alias QA, https://qsc--qa.sandbox.my.salesforce.com) and connect it to the Copilot app.

What went wrong: [describe what you see, e.g. "login says authentication failed" or "the chat says No org found"]

Background that may matter:
- Our company security tool (Netskope) replaces website certificates. This often causes the error SELF_SIGNED_CERT_IN_CHAIN.
- The fix I already tried: I ran a PowerShell script that saves the Netskope certificates to %USERPROFILE%\certs\netskope-ca.pem and sets the user environment variable NODE_EXTRA_CA_CERTS to that file. I then closed and reopened PowerShell and the Copilot app.
- The Copilot app's "salesforce" connector must have the arguments: -y @salesforce/mcp --orgs QA,PROD --toolsets orgs,metadata,data
- I have attached screenshots of the error and of the result of `sf org list`.

Please: 1) tell me what the screenshots show, 2) give me one command or action at a time and wait for my result, 3) never ask me to disable security checks, and 4) never ask me to deploy or change anything in Salesforce. Only read data, and only use QA, never production.
```
