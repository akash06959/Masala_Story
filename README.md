# Masala Story - E-commerce Spice Shop

A Django-based e-commerce web application specializing in authentic Indian spices. This project provides a complete online spice marketplace where customers can browse, purchase, and manage their spice orders.

## 🌟 Features

### Core Functionality
- **Product Catalog**: Complete product management with categories, variants, and images
- **User Authentication**: Custom user model with profile management
- **Shopping Cart**: Session-based cart with wishlist functionality
- **Order Management**: Complete order processing and history
- **Payment Integration**: Mock payment system with validation
- **Product Reviews**: 5-star rating system with user reviews
- **Inventory Management**: Real-time stock tracking

### Product Categories
- Whole Spices
- Powdered Spices  
- Spice Blends
- Herbs & Leaves
- Flakes & Crushed

### User Interface
- **Responsive Design**: Mobile-first approach with Bootstrap 5
- **Modern UI**: Clean design with gradient backgrounds and hover effects
- **Search & Filter**: Product search with category filtering
- **Image Gallery**: Multiple product images with thumbnails

## 🛠️ Technology Stack

- **Backend**: Django 5.2.7
- **Database**: SQLite3 (development)
- **Frontend**: Bootstrap 5.3.3 + Custom CSS
- **Authentication**: Django's built-in user system
- **Media Handling**: Django's file handling for images

## 📁 Project Structure

```
Masala_Story/
├── accounts/          # User authentication and profiles
├── cart/             # Shopping cart and order management
├── catalog/          # Product catalog and reviews
├── core/             # Main app with custom user model
├── inventory/        # Stock management
├── spice_shop/       # Django project settings
├── static/           # CSS, images, and static files
├── templates/        # HTML templates
├── media/            # User uploaded files
└── manage.py         # Django management script
```

## 🚀 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/akash06959/Masala_Story.git
   cd Masala_Story
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser**
   ```bash
   python manage.py createsuperuser
   ```

6. **Seed sample data (optional)**
   ```bash
   python manage.py seed_products
   ```

7. **Run the development server**
   ```bash
   python manage.py runserver
   ```

8. **Access the application**
   - Open your browser and go to `http://127.0.0.1:8000/`
   - Admin panel: `http://127.0.0.1:8000/admin/`

## 📱 Usage

### For Customers
1. **Browse Products**: Explore the spice catalog by category
2. **Search**: Use the search bar to find specific spices
3. **Add to Cart**: Add products to your shopping cart
4. **Create Account**: Sign up for order tracking and wishlist
5. **Checkout**: Complete your purchase with payment details
6. **Track Orders**: View your order history and status

### For Administrators
1. **Product Management**: Add, edit, and manage products
2. **Category Management**: Organize products into categories
3. **User Management**: Manage customer accounts
4. **Order Tracking**: Monitor and process orders
5. **Inventory Control**: Track stock levels

## 🗄️ Database Models

### Key Models
- **User**: Extended user model with phone and marketing preferences
- **Category**: Hierarchical product categories
- **Product**: Main product information with pricing and stock
- **ProductVariant**: Different sizes/packaging options
- **ProductImage**: Multiple product images
- **Review**: User reviews and ratings
- **Address**: User delivery addresses

## 🎨 Customization

### Adding New Products
1. Go to Django admin panel
2. Navigate to Catalog > Products
3. Add new product with details, images, and pricing
4. Set category and stock quantity

### Styling
- Modify `static/css/theme.css` for custom styling
- Update templates in the `templates/` directory
- Bootstrap classes can be customized in templates

## 🔧 Development

### Running Tests
```bash
python manage.py test
```

### Creating Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### Collecting Static Files
```bash
python manage.py collectstatic
```

## 📝 API Endpoints

### Main URLs
- `/` - Homepage
- `/products/` - Product catalog
- `/cart/` - Shopping cart
- `/accounts/` - User authentication
- `/admin/` - Django admin panel

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Akash** - [GitHub Profile](https://github.com/akash06959)

## 🙏 Acknowledgments

- Django framework for the robust backend
- Bootstrap for the responsive frontend
- All contributors who helped improve this project

## 📞 Support

If you have any questions or need help, please:
- Open an issue on GitHub
- Contact the author via GitHub

---

**Made with ❤️ for spice lovers**
