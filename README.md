![PitchLab wordmark](assets/logo.svg)

# PitchLab — Find the player. See the fit.

**Free Windows desktop scouting for Football Manager 2027.**

PitchLab is a personal software engineering and applied mathematics project that helps Football Manager players find recruitment candidates based on their own footballing priorities. Define who qualifies, choose which qualities matter, and understand how each player fits your brief.

**Created by Guy Luzon**

> **Desktop release candidate · Private access by request**  
> PitchLab is being finalized as a permanently free, locally running Windows application. The current desktop candidate has passed local automated checks but has **not yet completed independent-PC acceptance**. There is no approved public download at this time.

## Request access to PitchLab Free

**[Request a private download link by email](mailto:getpitchlab@gmail.com?subject=PitchLab%20Free%20-%20Download%20Access%20Request&body=Hello%2C%0A%0AI%27d%20like%20to%20request%20access%20to%20the%20free%20Windows%20version%20of%20PitchLab.%0A%0AThank%20you.)**

Or write to **getpitchlab@gmail.com**. Access is provided individually when an approved build is available. Sending a request does not guarantee immediate access.

- **Free to use:** no subscription, payment, activation or PitchLab account.
- **Local processing:** FM save files are read and evaluated on your computer, not uploaded to a PitchLab server.
- **Windows desktop experience:** a native application window powered by a bundled Python/Streamlit backend and Microsoft WebView2.
- **Not open source:** PitchLab's own application source remains private. The freeware terms supplied with the application govern use; third-party software retains its own licenses.

Email requests are used to respond about download access, not to enroll you in a mailing list. The project's website is being updated to match this approach.

## How it works

### 1. Start with your save

Select an FM27 `.fm` file and run the explicit, read-only compatibility check. PitchLab does not modify the original save.

![Earlier PitchLab save screen showing the three-step local scouting workflow](screenshots/01-home.png)

### 2. Define your kind of player

Set eligibility filters such as target positions, maximum age and minimum attribute ratings. Then assign importance points to the attributes you value. **Filters determine who qualifies; points influence the order of qualifying players.**

You can also balance Current Ability (CA) and Potential Ability (PA) and select a pricing policy.

![Earlier PitchLab recruitment-brief view showing attribute priorities](screenshots/02-configuration.png)

### 3. Find players who fit

Run a scouting search to see qualifying players ranked against your brief. Match Scores use a **deterministic 0–100 heuristic scale**: they are not probabilities of success, predictive guarantees or percentiles within the save.

**Quality Only** applies no price deduction. Price-aware policies use the existing calibrated deductions and require explicit acknowledgement of the experimental EUR assumption. Price is not a hard maximum-cost filter.

![Earlier PitchLab shortlist showing fictional players](screenshots/03-shortlist.png)

### 4. Understand the result

Open a profile to inspect the attributes and score explanations, then move between shortlisted players with **Previous** and **Next**. Use the results to inform your decisions, not replace your judgment.

![Earlier PitchLab example player profile with a score explanation](screenshots/04-player-profile.png)

*These screenshots show fictional demonstration data from an earlier interface revision. They do not depict the final native Desktop window or every current UX improvement.*

## Desktop technology and privacy

- The current candidate targets **Windows 11, 64-bit**. It bundles the Python runtime, so users do not need to install Python separately.
- The desktop shell uses **WinForms and Microsoft WebView2**; the scouting engine and Streamlit UI run against a server bound locally to `127.0.0.1`.
- The application does not require a hosted PitchLab account, subscription, cloud save processing or PitchLab telemetry.
- **Important distinction:** Microsoft WebView2 may independently connect to Microsoft services for runtime, security or diagnostic purposes. The purpose and payload of connections observed during local testing were not independently verified. PitchLab does **not** claim that the entire application has zero external network activity.
- Private saves, derived player data and local results are not published in this repository.

## Compatibility and limitations

PitchLab's FM27 save integration remains **experimental**. Structural validation does not independently establish the meaning or accuracy of every decoded field. Processing can reveal information normally hidden in Football Manager.

The current scouting workflow focuses on **outfield players**. Very large saves (over 100 MB), Windows 10, and configurations outside the tested environment have not been certified. The new Desktop candidate has not yet completed the required real-save acceptance test on a second Windows 11 PC.

For price-aware scoring, unchanged extracted transfer values are interpreted as EUR **only after explicit user confirmation**; their stored units have not been independently verified. No currency conversion is performed.

The application is currently unsigned, so Windows may display a security warning. Do not disable security protections to install or run it.

## Project status and repository scope

**Current direction:** complete and maintain PitchLab as a free, low-maintenance Windows desktop application and portfolio project. The previously considered paid Pro direction is not being developed as part of this release.

**Current candidate:** PitchLab Desktop `0.6.0b3`, awaiting independent Windows 11 acceptance and separate release authorization. The existing browser-based beta remains a fallback.

This GitHub repository is a **public project showcase**, not the application source repository or a software-distribution channel. It contains branding and demonstration material only. The executable, private source code, FM saves, credentials and test data are not published here.

## Unofficial project

PitchLab is an independent, unofficial project. It is not affiliated with, endorsed by or sponsored by Sports Interactive or SEGA. Football Manager, Sports Interactive and SEGA names and marks remain the property of their respective owners.
