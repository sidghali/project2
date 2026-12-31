# Markov Logger Researcher Guide

Markov Logger is a Chrome extension that records social media usage. In specific, it can record which YouTube thumbnails people are shown, hover over, and click. This guide covers running an experiment, analyzing the data, and viewing the results for a researcher for a YouTube study.

## How it fits together

```
Extension -> Firestore -> Notebooks -> Researcher Dashboard
(records)    (stores)     (analyzes)   (shows results)
```

Folder:
| `src/`, `static/`, `manifests/` | The Chrome extension |
| `dashboard/` | The researcher dashboard (React) |
| `analysis/` | Python notebooks that analyse the data and publish results |

New data is stored automaticall, but **the dashboard only updates when someone runs the analysis Python scripts**.

## What you need

- Google Chrome
- [Node.js](https://nodejs.org) (includes `npm`)
- Python 3
- A Google account on the researcher list (see "Get dashboard access")
- To run the analysis: a Firebase admin key (see "Set up analysis")

## First-time setup

### 1. Get the code

```bash
git clone REPOSITORY-LINK
cd markov-logger
npm install
```

### 2. Set up dashboard 

```bash
cd dashboard 
npm install
npm run dev
```
Open the address it prints (usually `http://localhost:5173`). Leave the terminal open while you use the dashboard, and press Ctrl+C to stop it.

### 3. Set up the Firestore rules 

The rules decide who can read and change data. The existing project already has them, so you only need this step for a new Firebase project, or if the rules change. 

1. Open **Firebase console -> Firestore Database -> Rules**
2. Replace what's there with contents of `firestore.rules`.
3. Click **Publish**.

| Collection | Who can use it |
|---|---|
| `users`, `test_users` | Each person, for their own data only |
| `experiments` | Researchers can read and create |
| `settings` | Any signed-in user can read. Researchers can change it. |
| `researchers` | Each person can check their own entry. Added only through the console. |

If you change the rules in the console, update `firestore.rules` to match. Changing only the file has no effect.

### 4. Get dashboard access

1. Open the dashboard and sign in with Google
2. If you aren't on the list, the page shows your user ID. Send it to the project owner.
3. The project owner opens **Firebase console -> Firestore Database -> `researchers`**, clicks  **Add document**, uses that ID as the **Document ID**, and adds a `name` field.
4. Refresh the dashboard.

Never add participants to `researchers`.

### 5. Set up analysis 

From the main folder: 

```bash
cd analysis
python3 -m vent .venv
source .venv/bin/activate 
pip install -r requirements.txt
```

On Windows, use `.venv\Scripts\activate` instead of the `source` line.

Then get the Firebase admin key:

1. In the Firebase console, go to **Project settings -> Service accounts -> Generate new private key**.
2. Save the file in `analysis/`. Its name must contain `firebase-adminsdk`.

> **This key gives full access to all participant data**, whatever the rules say. Never commit it, email it, or put it in the dashboard. Only people who run the analysis should have one.

## Running an experiment 

### 1. Create it

1. On the dashboard, click **New experiment**.
2. Enter a name and description, and choose what to record: impressions, hovers, and clicks.
3. Click **Create experiment**, then **Make active**.

Keep all three ticked if you plan to use the EM model. Without impressions, you can't calculate click or hover rates.

Only one experiment is active at a time, and every participant's extension follows it. Changing it affects YouTube sessions only.

### 2. Build the extension

From the main folder:

| Command | Creates | Saves data to | Use it for |
|---|---|---|---|
| `npm run start` | `dist-dev` | `test_users` | Testing |
| `npm run build` | `dist-prod` | `users` | Participants |

`npm run start` keeps running. Press Ctrl+C once it says `compiled successfully`.

### 3. Test before sending it out

1. In `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose `dist-prod`.
2. Click the extension's icon and sign in.
3. Close any YouTube tabs, open a new one, then scroll, hover over a video for more than one second, and click one.
4. Close the tab, which saves the data.
5. In Firestore, open `users` -> your ID -> `sessions` and check the newest session.
6. Delete the test session from the extension's popup.

### 4. Send it to participants

1. Zip the `dist-prod` folder and share it with participants with the install instructions below.
2. If Google sign-in is in testing mode, add each participant's Gmail address in **Google Cloude console -> Google Auth Platform -> Audience -> Test users**.

> **Participant instructions (Chrome on a computer)**
> 1. Unzip the file
> 2. Go to `chrome://extensions` and turn on **Developer mode** in the top right.
> 3. Click **Load unpacked** in the top right, and choose the `dist-prod` folder.
> 4. Click the extension's icon and sign in with the Gmail address you gave the researcher team. If Google says the app isn't verified, click **Continue**.
> 5. Close any open YouTube tabs, then use YouTube as you normally would.
>
> To stop, click **Remove** on the extension.

## Analyzing the data

1. In Firestore, open `experiments` and copy your experiment's **Document ID**.
2. In `analysis/01.py`, set `EXPERIMENTS` to that ID.
3. Run the scipts in order.
4. Scripts 07 and 08 end with a "Published" message showing the experiment's ID.
5. Refresh the dashboard.

| Scripts | What they do |
|---|---|
| 01 | Downloads the chosen experiment's sessions |
| 02 to 06 | Prepare the data, download thumbnails and measure their features |
| 07 | Runs the EM model and publishes the main results |
| 08 | Compares models by cross-validation and publishes them |

- Always start from script 01 when there's new data. Running only 07 reuses old data/files.
- Each run replaces the local data files, so copy them first if you want to keep them.

## Reading the dashboard

| Section | What it shows |
|---|---|
| Overview | How much data the results are based on |
| Model menu | Switches between the EM model and simpler models |
| Row and column heatmaps | Estimated chance that a thumbnail was **noticed** |
| Feature weights | How each feature relates to clicks. Blue intervals stay on one side of zero. |
| Actual rates | Click and hover rates straight from the data, with no model |
| Data from each participant | Whether one person dominates the data |
| Model comparison | How well each model predicts people it hasn't seen |


