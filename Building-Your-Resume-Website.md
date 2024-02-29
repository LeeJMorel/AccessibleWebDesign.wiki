Congratulations on setting up your development environment! Now, let's dive into the exciting process of building your resume website. In this section, we'll cover everything from launching your website using the pre-installed `gh-pages` library to designing your resume page and adding content with styling.

## Launching Your Personal Website

### Step-by-Step Guide with gh-pages

Launching your website involves deploying it to a hosting platform. We'll use the pre-installed `gh-pages` library for this. Follow these steps:

1. **Open Your Project in Visual Studio Code:**
   - Launch Visual Studio Code.
   - Open the folder containing your Accessible Web Design project.

2. **Update the Homepage Property:**
   - Open your `package.json` file.
   - Add or update the `"homepage"` property with the URL of your GitHub Pages. For example:
     `"homepage": "https://your-username.github.io/",`

3. **Commit and Push Your Changes:**
   - Use the Source Control view in Visual Studio Code to commit your changes.
   - Push the changes to your GitHub repository:
     `git push origin main`

4. **Deploy Your Website:**
   - Run the following command in the terminal to deploy your website or after you make any website changes:
     `npm run deploy`

5. **Configure GitHub Pages Branch:**
   - Open your GitHub repository in a web browser.
   - Go to the "Settings" tab.
   - Scroll down to the "GitHub Pages" section.
   - In the "Source" dropdown, select "gh-pages" branch.

6. **View your website:**
   - Visit the specified homepage URL (e.g., `https://your-username.github.io/`) to view your deployed website.

## Designing Your Resume Page

Now that your website is live, let's explore best practices and the folder layout to understand the structure of your project. Before we dive into modifications, it's crucial to start by designing the visuals of your resume page using the provided Figma template.

### Design Your Website with Figma

[Figma](http://tinyurl.com/AccessibleWebDesign) provides an interactive tutorial on accessibility visual design. Follow these steps:

1. Visit [Figma Tutorial](http://tinyurl.com/AccessibleWebDesign) for an interactive tutorial.
2. Explore accessibility design principles and customize colors, layouts, and content for your resume website.
3. Use the provided template to experiment with different visual elements.
4. Save your customized design for reference.

### Best Practices and Folder Layout

Your project structure is organized to make it easy to manage different aspects of your resume website. Here's a breakdown of the main folders and files under the `src` directory:

- **`assets` Folder:**
  - Contains essential assets such as images and icons used in your projects. You can replace or add new assets in this folder.

- **`components` Folder:**
  - Includes reusable React components that make up different sections of your website. For example:
    - `ProjectCard.tsx` for displaying project details.
    - `SkillIcons.tsx` for showcasing your skills with interactive icons.

- **`sections` Folder:**
  - Houses individual sections of your website, each represented by a React component. For example:
    - `About.tsx` for your personal information.
    - `Contact.tsx` for providing contact details.
    - `Education.tsx`, `Experience.tsx`, `Project.tsx`, and `Skill.tsx` for showcasing respective sections.

- **`App.css`, `App.tsx`, `index.css`, `main.tsx`, `vite-env.d.ts`:**
  - Files that contribute to the overall structure and styling of your React application.
  - `App.css` contains all the css styles for the website.
  - `App.tsx` is your homepage, it contains the headers, navigation, footers, and main body of information that interacts with the secitons.

### Modifying Your Website

Once you've designed the visuals using Figma, you can proceed to make modifications to your resume website:

1. **Understanding Component Files:**
   - Explore the `components` folder to find individual React components. Each file represents a specific part of your website that may be used multiple time.

2. **Customizing Content:**
   - Open section files in your preferred code editor (such as Visual Studio Code).
   - Modify text content, images, or any information you want to update.

3. **Folder Structure Best Practices:**
   - Keep your project organized by following the existing folder structure.
   - If you decide to add new sections, components, or assets, create additional folders accordingly.

4. **Styling Modifications:**
   - Make simple styling changes by updating the CSS in `App.css` or specific component styles.

5. **Preview Changes Locally:**
   - After making changes, run your project locally using `npm run dev` to preview modifications in your browser at [http://localhost:3000](http://localhost:3000).

Remember, designing the visuals first helps in creating a cohesive and appealing website. The Figma tutorial serves as a valuable resource for understanding accessibility design principles.


## Adding Content and Styling

With your layout in place, let's add relevant content and apply styles to make your resume website visually appealing:

1. **Populate Your Resume:**
   - Create sections for personal information, education, work experience, skills, etc.
   - Use semantic HTML tags to structure your content.

2. **Apply Styles:**
   - Use CSS to style your resume page.
   - Consider using a CSS framework like Bootstrap or Tailwind CSS for additional styling options.

3. **Optimize for Accessibility:**
   - Continue ensuring that your website is accessible by using color contrasts, readable fonts, and accessible navigation.

## Congratulations!

You've successfully launched your first website, designed a clean resume page, and added compelling content with styles. Your Accessible Web Design project is now ready to showcase your skills and experiences to the world.

Continue by exploring accessibility web design principles in the next section: [Accessibility Web Design](https://github.com/LeeJMorel/AccessibleWebDesign/wiki/Accessibility-Web-Design).