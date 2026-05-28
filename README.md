# QuirkForge - 71EB445

## Unleash Your Extraordinary: A Digital Crucible for the Unconventional

[![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-CC0000?style=for-the-badge&logo=ruby-on-rails&logoColor=white)](https://rubyonrails.org/)
[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=for-the-badge&logo=ruby&logoColor=white)](https://www.ruby-lang.org/en/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/github/workflow/status/yourusername/quirkforge/Ruby%20on%20Rails?label=Build)](https://github.com/yourusername/quirkforge/actions)
[![Total Users](https://img.shields.io/badge/users-10k%2B-blue)](https://quirkforge.com)
[![Open Issues](https://img.shields.io/github/issues/yourusername/quirkforge)](https://github.com/yourusername/quirkforge/issues)

---

## 🚀 About the Project

**QuirkForge - 71EB445** is more than just a website; it's a vibrant digital ecosystem crafted for the unconventional. In a world increasingly homogenized by mainstream trends, QuirkForge stands as a beacon for individuality, creativity, and the beautifully bizarre. This Ruby on Rails application provides a dedicated platform where individuals can share, discover, and celebrate their most unique ideas, passions, hobbies, inventions, and art – their "quirks."

From the meticulously documented process of building a miniature steam engine powered by recycled teabags, to a gallery showcasing abstract art created solely with household spices, or a detailed blueprint for an automated cat feeder that also plays lullabies – if it's genuinely original and a little bit out there, it belongs on QuirkForge.

**Our Vision:**
To foster a global community where creativity knows no bounds, encouraging users to step beyond conventional thinking, learn from diverse perspectives, and find inspiration in the extraordinary everyday. We believe that every unique mind deserves a stage, and every groundbreaking idea, no matter how niche, deserves an audience that appreciates its distinct charm.

**Why QuirkForge?**
We built QuirkForge to solve a fundamental challenge: finding a dedicated space for truly original content that often gets lost in the noise of general-purpose social media platforms. While many platforms encourage sharing, they rarely offer the nuanced categorization, focused audience, and appreciative environment that genuinely unique content demands. QuirkForge fills this void, creating a curated experience for both creators and discoverers of the exceptional.

**Built With:**
This project harnesses the power and elegance of Ruby on Rails, providing a robust, scalable, and maintainable backend. We've prioritized a clean, intuitive user interface to ensure the focus remains on the quirks themselves, while leveraging modern frontend techniques for a smooth and engaging user experience.

---

## ✨ Key Features

QuirkForge is packed with functionalities designed to empower creators and enthrall explorers. Here's a deeper dive into what makes it special:

*   **Robust User Authentication & Authorization:**
    *   **Secure Sign-up & Login:** Implemented with `Devise`, ensuring industry-standard security practices for user accounts.
    *   **Personalized Profiles:** Each user gets a unique profile showcasing their uploaded quirks, activities, followers, and following count. Users can customize their profile with an avatar, a short bio, and links to their personal websites or other social media.
    *   **Role-Based Access Control:** Differentiates between standard users and administrative accounts, allowing for future expansion of moderation and platform management tools.

*   **Comprehensive Quirk Management System:**
    *   **Intuitive Quirk Creation:** A rich text editor (e.g., Trix or Action Text) allows users to craft detailed descriptions of their quirks, embedding images, videos, and formatted text seamlessly.
    *   **Categorization & Tagging:** Users can assign multiple categories and custom tags to their quirks, enhancing discoverability and organization. This includes a robust tag cloud and category browsing system.
    *   **Media Uploads with Active Storage:** Easily upload multiple images, and potentially videos or PDFs, directly associated with a quirk. Files are securely stored and efficiently delivered.
    *   **Draft & Publish Functionality:** Users can save quirks as drafts and publish them when ready, allowing for iterative content creation.
    *   **Full CRUD Operations:** Users have complete control over their quirks – Create, Read, Update, and Delete – directly from their personalized dashboards.

*   **Dynamic Discovery & Exploration:**
    *   **Powerful Search Functionality:** A comprehensive search bar allows users to find quirks by keywords, titles, descriptions, categories, or tags.
    *   **Trending & Popular Quirks:** Algorithmically highlights quirks that are currently generating the most engagement, ensuring fresh and exciting content is always visible.
    *   **Curated Categories & Collections:** Browse quirks by predefined categories (e.g., "DIY Inventions," "Unusual Art," "Unique Hobbies," "Conceptual Designs") or explore user-created collections.
    *   **Recommended Quirks:** A sophisticated recommendation engine (future enhancement) suggests quirks based on user activity, preferences, and interactions, personalizing the discovery experience.

*   **Engaging Community Interaction:**
    *   **"Forge" (Upvote/Like) System:** Users can show appreciation for quirks by "forging" them, a unique term for liking or upvoting, contributing to a quirk's popularity score.
    *   **Rich Commenting System:** Engage in discussions directly on quirk pages. Comments support threaded replies for organized conversations.
    *   **Share Functionality:** Easily share quirks across other social media platforms, extending the reach of unique creations.
    *   **Following System:** Users can follow their favorite creators to receive updates on their new quirks, fostering a loyal audience.
    *   **Bookmarking/Saving Quirks:** Users can bookmark quirks they find interesting for later viewing or inspiration.

*   **Real-time Notifications:**
    *   Stay updated with activity relevant to you: new followers, comments on your quirks, mentions, or when a quirk you follow is updated. Notifications are delivered in real-time using WebSockets (Action Cable).

*   **Responsive and Intuitive User Interface:**
    *   **Mobile-First Design:** The application is built with a responsive design philosophy, ensuring a seamless and enjoyable experience across all devices, from desktops to smartphones.
    *   **Clean & Modern Aesthetics:** A minimalist yet engaging design prioritizes content visibility and user readability, powered by a modern CSS framework (e.g., Tailwind CSS or Bootstrap).
    *   **Interactive Frontend:** Leverages Hotwire (Stimulus & Turbo) for a dynamic, fast, and "single-page application" like feel without the complexity of a heavy JavaScript framework.

*   **Administrative Tools (for platform maintainers):**
    *   A dedicated admin dashboard allows for content moderation (flagging/removing inappropriate quirks or comments), user management (suspending accounts), and site statistics monitoring.

---

## 🛠️ Installation

Follow these detailed steps to get QuirkForge up and running on your local development machine.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version 3.1.x or higher.
    *   *Recommendation:* Use `rbenv` or `RVM` for managing Ruby versions.
    ```bash
    # Check Ruby version
    ruby -v
    ```
*   **Rails:** Version 7.0.x or higher.
    ```bash
    # Check Rails version
    rails -v
    ```
*   **PostgreSQL:** Version 12.x or higher. QuirkForge uses PostgreSQL as its primary database.
    *   *Installation Guides:*
        *   **macOS (Homebrew):** `brew install postgresql`
        *   **Ubuntu/Debian:** `sudo apt update && sudo apt install postgresql postgresql-contrib libpq-dev`
        *   **Windows:** Download installer from [PostgreSQL website](https://www.postgresql.org/download/windows/)
    *   Ensure PostgreSQL server is running and you have appropriate permissions.
*   **Node.js:** Version 14.x or higher. Required for JavaScript dependencies.
    ```bash
    # Check Node.js version
    node -v
    ```
*   **Yarn:** Version 1.x or higher. Used for managing JavaScript packages.
    ```bash
    # Check Yarn version
    yarn -v
    ```
    *   If you don't have Yarn: `npm install --global yarn`
*   **Git:** For cloning the repository.
    ```bash
    # Check Git version
    git --version
    ```

### Step-by-Step Setup

1.  **Clone the Repository:**
    Open your terminal or command prompt and clone the QuirkForge repository:
    ```bash
    git clone https://github.com/yourusername/quirkforge-71EB445.git
    ```
    *(Replace `yourusername` with the actual GitHub username/organization if this is a fork)*

2.  **Navigate to the Project Directory:**
    ```bash
    cd quirkforge-71EB445
    ```

3.  **Install Ruby Gems:**
    Install all the required Ruby gems specified in the `Gemfile`:
    ```bash
    bundle install
    ```
    *   *Troubleshooting:* If you encounter issues (e.g., with `pg` gem), ensure you have PostgreSQL development headers installed (`libpq-dev` on Debian/Ubuntu, or `brew install pg` on macOS if using Homebrew for Ruby).

4.  **Install JavaScript Dependencies:**
    Install frontend dependencies using Yarn:
    ```bash
    yarn install
    ```

5.  **Database Setup:**
    QuirkForge uses PostgreSQL.

    *   **Create Databases:** Create the development and test databases.
        ```bash
        rails db:create
        ```
    *   **Run Migrations:** Apply all pending database migrations to set up the schema.
        ```bash
        rails db:migrate
        ```
    *   **Seed Initial Data (Optional but Recommended):**
        To get some sample data and an initial admin user to play with, run the seed file:
        ```bash
        rails db:seed
        ```
        *   *Note:* The seed file typically creates an initial administrator user (e.g., `admin@example.com` with password `password`). Check `db/seeds.rb` for exact credentials or adjust them after login.

6.  **Environment Variables:**
    QuirkForge may rely on certain environment variables for sensitive data or API keys.

    *   Create a `.env` file in the project root based on `.env.example`.
        ```bash
        cp .env.example .env
        ```
    *   Open `.env` and populate the necessary variables. At a minimum, you'll need:
        *   `RAILS_MASTER_KEY`: This is crucial for decrypting Rails credentials. You can find yours in `config/master.key`. Copy its content into `.env`.
        *   `DEVISE_SECRET_KEY`: Generate a secure key using `rails secret`.
        *   If using cloud storage (e.g., AWS S3, Google Cloud Storage) via Active Storage, you'll need credentials like `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, etc.

    *   *Example `.env` structure (minimal):*
        ```ini
        RAILS_MASTER_KEY=YOUR_MASTER_KEY_HERE
        DEVISE_SECRET_KEY=YOUR_DEVISE_SECRET_KEY_HERE
        ```
    *   Ensure your `.env` file is excluded from version control (it should already be in `.gitignore`).

7.  **Run the Rails Server:**
    Start the Rails development server:
    ```bash
    rails s
    ```
    This will usually start the server on `http://localhost:3000`.

8.  **Access QuirkForge:**
    Open your web browser and navigate to:
    ```
    http://localhost:3000
    ```
    You should now see the QuirkForge welcome page! Register a new account or log in with the seeded admin credentials.

### Running Tests

It's always a good practice to run the test suite to ensure everything is working as expected.

```bash
rails test
# Or if using RSpec
bundle exec rspec
```

---

## 💻 Technologies Used

QuirkForge is built upon a modern, robust, and delightful technology stack:

*   **Backend Framework:**
    *   [**Ruby on Rails**](https://rubyonrails.org/) - The bedrock of the application, providing MVC architecture, convention over configuration, and a rich ecosystem. (Version 7.0.x)
    *   [**Ruby**](https://www.ruby-lang.org/en/) - The elegant, object-oriented language powering Rails. (Version 3.1.x)
*   **Database:**
    *   [**PostgreSQL**](https://www.postgresql.org/) - A powerful, open-source relational database known for its reliability, feature robustness, and performance. (Version 12.x+)
*   **Authentication:**
    *   [**Devise**](https://github.com/heartcombo/devise) - A flexible authentication solution for Rails.
*   **Frontend & Interactivity:**
    *   [**Hotwire (Turbo & Stimulus)**](https://hotwired.dev/) - For building fast, modern, and highly interactive user interfaces with minimal JavaScript, leveraging HTML over the wire.
    *   [**Tailwind CSS**](https://tailwindcss.com/) - A utility-first CSS framework for rapidly building custom designs without leaving your HTML.
    *   [**Trix Editor**](https://trix-editor.org/) (integrated via Action Text) - A rich text editor for creating beautiful and detailed quirk descriptions.
*   **Asset Management:**
    *   [**Yarn**](https://yarnpkg.com/) - Fast, reliable, and secure dependency management for JavaScript.
    *   [**Sprockets/Propshaft**](https://github.com/rails/propshaft) - Rails' asset pipeline for compiling and serving frontend assets.
*   **File Uploads:**
    *   [**Active Storage**](https://guides.rubyonrails.org/active_storage_overview.html) - Rails' integrated solution for uploading files to a cloud storage service (e.g., AWS S3, Google Cloud Storage) or locally.
*   **Background Jobs (Potential Future/Current Use):**
    *   [**Sidekiq**](https://sidekiq.org/) - High-performance background processing for Ruby, often used with Redis.
    *   [**Redis**](https://redis.io/) - An open-source, in-memory data store used as a message broker for Sidekiq and for caching.
*   **Testing Frameworks:**
    *   [**Minitest**](https://guides.rubyonrails.org/testing.html) - Ruby's built-in testing framework, used for unit, functional, and integration tests. (Rails default)
    *   [**Capybara**](https://github.com/teamcapybara/capybara) - An acceptance test framework for web applications.
*   **Code Quality & Linting:**
    *   [**RuboCop**](https://rubocop.org/) - A Ruby static code analyzer and code formatter, enforcing community-driven style guides.

---

## 🤝 Contributing

We warmly welcome contributions from the community to make QuirkForge even better! Whether it's reporting bugs, suggesting new features, improving documentation, or submitting code, your input is highly valued.

### How to Contribute

1.  **Fork the Repository:**
    Start by forking the `quirkforge-71EB445` repository to your GitHub account.

2.  **Clone Your Fork:**
    Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/yourusername/quirkforge-71EB445.git
    cd quirkforge-71EB445
    ```
    *(Replace `yourusername` with your actual GitHub username)*

3.  **Create a New Branch:**
    Before making any changes, create a new branch for your feature or bug fix. Use a descriptive name:
    ```bash
    git checkout -b feature/your-awesome-feature
    # or
    git checkout -b bugfix/fix-that-nasty-bug
    ```

4.  **Set Upstream (Optional but Recommended):**
    To easily pull updates from the original repository:
    ```bash
    git remote add upstream https://github.com/original-repo-owner/quirkforge-71EB445.git
    ```
    Then, to update your local `main` branch: `git checkout main && git pull upstream main`

5.  **Make Your Changes:**
    Implement your feature or fix the bug. Adhere to the existing code style and best practices.

    *   **Code Style:** We use RuboCop to maintain consistent Ruby code style. Please run `bundle exec rubocop -A` before committing to auto-correct style offenses.
    *   **Testing:** Whenever possible, add tests for new features or bug fixes. Ensure all existing tests pass (`rails test`) before submitting your changes.
    *   **Documentation:** Update the README or other relevant documentation if your changes affect functionality or installation.

6.  **Commit Your Changes:**
    Write clear, concise, and descriptive commit messages. A good commit message explains *what* was changed and *why*.
    ```bash
    git add .
    git commit -m "feat: Add user profiles and quirk dashboard"
    # or
    git commit -m "fix: Resolve issue with comment deletion"
    ```

7.  **Push to Your Fork:**
    Push your changes to your fork on GitHub:
    ```bash
    git push origin feature/your-awesome-feature
    ```

8.  **Create a Pull Request (PR):**
    *   Go to your forked repository on GitHub.
    *   You should see a "Compare & pull request" button. Click it.
    *   Provide a detailed description of your changes in the pull request body.
    *   Reference any related issues (e.g., "Closes #123" or "Fixes #456").
    *   Submit your pull request.

### Code of Conduct

To ensure a welcoming and inclusive environment for everyone, QuirkForge adheres to a [Code of Conduct](CODE_OF_CONDUCT.md). Please review and follow it in all your interactions with the project.

### Reporting Bugs and Suggesting Features

*   **Bugs:** If you find a bug, please open an issue on GitHub. Include detailed steps to reproduce the bug, expected behavior, actual behavior, and your environment (OS, Ruby/Rails versions).
*   **Feature Requests:** Have a brilliant idea for QuirkForge? Open an issue and describe your proposed feature, why it would be beneficial, and how it might work.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

The MIT License allows you to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, and to permit persons to whom the software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

**THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.**

---

## 📧 Contact & Support

We'd love to hear from you!

*   **GitHub Issues:** The best place for bug reports, feature requests, and general questions about the project.
    [https://github.com/yourusername/quirkforge-71EB445/issues](https://github.com/yourusername/quirkforge-71EB445/issues)
*   **Email:** For more direct inquiries or collaborations, feel free to reach out to the project maintainers:
    `support@quirkforge.com` (Example email)

---

## 🙏 Acknowledgements

We extend our sincere gratitude to:

*   The entire [Ruby on Rails](https://rubyonrails.org/) community for building and maintaining such an incredible framework.
*   All the creators and maintainers of the open-source libraries and gems that QuirkForge relies upon. Your work makes projects like this possible.
*   Every contributor, no matter how small their contribution, who helps make QuirkForge a better place for unique minds.
*   The visionaries and dreamers whose quirks inspire us every day.

---
**Thank you for your interest in QuirkForge - 71EB445! We hope you enjoy exploring and contributing to this unique platform.**