## 🛠️ Features

### Blog App
- Create posts with title, content, and created date
- List all posts on the homepage
- View detail page for each post
- Edit and delete posts
- Uses Django Forms and Templates

---

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/Melese-byte/Django-Blog-App.git
cd Django-Blog-App
apply migrations
python manage.py makemigrations
python manage.py migrate
Project Structure
mysite/
├── manage.py
├── blogapp/          # Project settings
├── blog/            # Blog app
│   ├── templates/blog/
│   │   ├── base.html
│   │   ├── post_list.html
│   │   ├── post_detail.html
│   │   ├── post_form.html
│   │   └── post_confirm_delete.html

