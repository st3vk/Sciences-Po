# Fix & Learn

> **Interactive student workshop**

**Fix & Learn** aims to give students the possibility to learn by themselves with the help of other students within their university. Ecological and based on human mutual help, Fix&Learn responds to a general need to help and grow with each other.

## 📚 About This Repository

This repository contains the source code for the Fix & Learn website, built using [Jekyll](https://jekyllrb.com/) and hosted on [GitHub Pages](https://pages.github.com/).

## 🚀 Getting Started

### Prerequisites

- GitHub account
- Basic understanding of Markdown
- Optional: Ruby and Jekyll for local development

### Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/st3vk/Sciences-Po.git
   cd Sciences-Po
   ```

2. **Install Jekyll (optional):**
   ```bash
   gem install bundler
   bundle install
   ```

3. **Run locally:**
   ```bash
   bundle exec jekyll serve
   ```
   
   Your site will be available at `http://localhost:4000`

4. **Or use GitHub Pages directly:**
   - Push changes to the `master` branch
   - GitHub Pages will automatically build and deploy your site

## 📁 Project Structure

```
Sciences-Po/
├── _config.yml          # Site configuration
├── _layouts/            # HTML layouts
│   └── default.html     # Main layout template
├── assets/              # Static assets
│   ├── css/             # Stylesheets
│   │   └── style.scss   # Main styles
│   ├── images/          # Images
│   │   ├── cover.jpg
│   │   ├── logo.jpg
│   │   └── [team photos]
│   └── pdf/             # PDF documents
├── about.md             # About page
├── index.md             # Home page
└── README.md            # This file
```

## 📝 Content Management

### Adding a New Page

1. Create a new `.md` file in the root directory
2. Add front matter (metadata at the top):
   ```markdown
   ---
   layout: default
   title: Page Title
   ---
   ```
3. Write your content in Markdown
4. Add the page to `_config.yml` menu if needed

### Updating the Menu

Edit the `menu` section in `_config.yml`:

```yaml
menu:
  - {'display_name': 'Home', 'page_name': 'index'}
  - {'display_name': 'About', 'page_name': 'about'}
  - {'display_name': 'New Page', 'page_name': 'new-page'}
```

## 🎨 Customization

### Changing Styles

Edit `assets/css/style.scss` to customize colors and styling:

```scss
// Headers
$header-title-color: white !default;
$header-subtitle-color: #e6142d !default;
$header-bg-color: #e6142d !default;

// Text
$section-headings-color: #e6142d !default;
$body-text-color: #606c71 !default;
```

### Adding Team Members

1. Upload member photos to `assets/images/`
2. Update `about.md` with new member information

## 📄 Resources

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://pages.github.com/)
- [Markdown Guide](https://www.markdownguide.org/)

## 🤝 Team

See [about.md](about.md) for team member information.

## 📜 License

This project is maintained by the Fix & Learn team.

## 🙏 Acknowledgments

- Sciences Po Paris for supporting student initiatives
- All contributors and team members

---

✨ **Made with love from Sciences Po Paris** ✨
