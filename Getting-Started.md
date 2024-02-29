# Getting Started

Welcome to the "Getting Started" guide for the Accessible Web Design project. In this section, we'll walk you through the process of setting up your development environment to run a React-ts website using npm. I have two sections in getting started, one assumes you have never coded previously and ensures all the tools are available. The other is for coders who are familiar with and have used tools such as the terminal, have installed other coding libraries, and already have either a code editor on their machine such as Visual Studio Code or Notepad++ or a full IDE such as IntelliJ.

- [Beginners](https://github.com/LeeJMorel/AccessibleWebDesign/wiki/Getting-Started#getting-started-for-beginners)
- [Advanced Developers](https://github.com/LeeJMorel/AccessibleWebDesign/wiki/Getting-Started#advanced-setup-for-experienced-developers)

## Getting Started for Beginners

If you've never coded before, this section is perfect for you. We'll ensure that all the necessary tools are available and guide you through each step.

### Prerequisites

Before you begin, ensure that you have the following software installed on your machine:

- **Node.js and npm:** [Install Node.js](https://nodejs.org/) to get started with JavaScript development. During installation Node.js will ask if you would like to install additional necessary libraries such as chocolaty, be sure to check this box to agree.

- **Git:** [Install Git](https://git-scm.com/) to manage your source code.

- **Visual Studio Code (recommended):** [Download VSCode](https://code.visualstudio.com/) as a lightweight code editor.

- **GitHub:** [Create an account](https://github.com/) so you can launch your website.

After installing, restart your machine to make sure everything updates correctly.

#### Step-by-Step Guide

1. **Open Visual Studio Code:**
   - If you don't have Visual Studio Code installed, [download and install it](https://code.visualstudio.com/).

2. Click on the "Extensions" icon on the sidebar or press `Ctrl+Shift+X` to open the Extensions view.

3. Search for and install the "Node.js" extension by Microsoft.

4. Search for and install the "Reactjs code snippets" extension for React development.

5. Search for and install the "GitLens" extension for GitHub.

6. **Clone the Project:**
   - Press `Ctrl+Shift+P` to open the Command Palette.
   - Type "Git: Clone" and select it.
   - Enter the repository URL (`https://github.com/LeeJMorel/AccessibleWebDesign.git`) and choose a local folder where you want to save the project.
   - Click "Open Repository" when prompted.

7. **Create a New Repository on GitHub:**
   - Open your web browser and go to [GitHub](https://github.com/).
   - Log in or create a new GitHub account.
   - [create a new public repository](https://github.com/new) named username.github.io, where username is your username (or organization name) on GitHub.
     - *If the first part of the repository doesn’t exactly match your username, it won’t work, so make sure to get it right.*
     - **Do not initialize it with a README or anything else in it, this needs to be an empty repository.**.

8. **Change Remote URL in VSCode:**
   - Go back to VSCode, open the Source Control view by clicking on the Source Control icon in the Activity Bar on the side of the window (or using `Ctrl+Shift+G`).
   - Click on the three dots (`...`) and select "Remote" > "Add Remote..."
   - Enter a name for the remote (e.g., "origin") and the URL of your newly created GitHub repository.
   - Save the changes.

9. **Stage and Commit Changes:**
   - Open the Source Control view in Visual Studio Code (click on the Source Control icon in the Activity Bar).
   - Review the changes in the Changes section.
   - Stage the changes by clicking the + button next to the files you want to commit.
   - Enter a commit message in the message box and click the checkmark to commit the changes.

10. **Push Changes to Your Repository:**
    - After committing, click on the three dots (...) in the Source Control view.
    - Select "Push."

11. **Verify Changes on GitHub:**
    - Visit your GitHub repository in a web browser.
    - Navigate to the code tab to see your changes.
    - Now, your changes are pushed to your own GitHub repository. Subsequent changes can be staged, committed, and pushed following the same steps.

12. **Run Your Project Locally:**
    - Press `Ctrl+Shift+P`, type "npm: Install All Dependencies," and select it.
    - Press `Ctrl+Shift+B`, select "npm: deploy," and press Enter. (This builds and deploys your project.)
    - Press `Ctrl+Shift+B`, select "npm: run dev," and press Enter. (This starts your development server.)
    - Access your new resume website preview at [http://localhost:3000](http://localhost:3000).

#### Congratulations!
You've successfully set up your development environment. In the next sections, we'll guide you through designing your resume page, adding content and styling, and exploring accessibility web design principles.

Continue to [Creating Your React-ts Project](https://github.com/LeeJMorel/AccessibleWebDesign/wiki/Building-Your-Resume-Website#creating-your-react-ts-project) to dive deeper into initializing your project and setting up the basic structure.

If you encounter any issues or have questions, refer to the Common Issues and Solutions section or reach out to Lee.

Happy coding!

## Advanced Setup for Experienced Developers
If you're already familiar with coding and have used tools like the terminal, installed coding libraries, and have a preferred code editor or IDE, follow these steps:

### Prerequisites
- Node.js and npm: Ensure you have Node.js installed by running:

  - `node -v` `npm -v` If not installed, [download and install Node.js](https://nodejs.org/).

  - #### Using nvm to install Node.js has less errors and is recommended if you are more familiar with command line installations

  - You might consider installing [nvm](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/) and install from there, but it is not required.

- Git: Verify your Git installation:

  - `git --version` If not installed, [install Git](https://git-scm.com/).

- Code Editor or IDE: Use your preferred code editor or IDE. If you don't have one, consider Visual Studio Code or IntelliJ IDEA.

#### Step-by-Step Guide

1. **Clone the Project:**
   - Open your terminal or command prompt.
   - Run the following command to clone the Accessible Web Design project:
     `git clone https://github.com/LeeJMorel/AccessibleWebDesign.git`

2. **Navigate to the Project:**
   - Change into the project directory:
     `cd AccessibleWebDesign`

3. **Install Dependencies:**
   - Install the project dependencies using npm:
     `npm install`

4. **Initialize GitHub Pages Repository:**
   - Create a new GitHub repository for your project on [GitHub](https://github.com/).
     - Name the repository as `your-username.github.io` (replace `your-username` with your GitHub username).
     - Do not initialize the repository with a README file or any other content.
     - Click "Create repository."
   - Note: If the first part of the repository doesn’t exactly match your username, it won’t work, so make sure to get it right.

5. **Change Remote Origin URL:**
   - To launch your personal website, change the remote origin URL:
     `git remote set-url origin https://github.com/your-username/your-repository.git`

5. **Add Initial Commit:**
   - Push the repository to the new origin:
     ```
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git push -u origin main
     ```

6. **Run the Project Locally:**
   - Deploy your website using npm:
     `npm run deploy`
   - Start the development server:
     `npm run dev`

7. **Access Your New React-ts App:**
   - Visit [http://localhost:3000](http://localhost:3000) in your web browser to view your new React-ts app.


#### Congratulations!
You've successfully set up your development environment. In the next sections, we'll guide you through designing your resume page, adding content and styling, and exploring accessibility web design principles.

Continue to [Creating Your React-ts Project](https://github.com/LeeJMorel/AccessibleWebDesign/wiki/Building-Your-Resume-Website#creating-your-react-ts-project) to dive deeper into initializing your project and setting up the basic structure.

If you encounter any issues or have questions, refer to the Common Issues and Solutions section or reach out to Lee.

Happy coding!




























































foo