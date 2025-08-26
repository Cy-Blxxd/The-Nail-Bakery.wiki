{ MapPin, Phone, Mail, Clock, Instagram, Facebook } from 'lucide-react';

export default function Footer() {
  return (
    <footer className="bg-gray-900 text-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          {/* Logo and Description */}
          <div className="col-span-1 lg:col-span-2">
            <div className="flex items-center gap-3 mb-4">
              <img 
                src="https://mocha-cdn.com/0198e6e7-1a45-713a-bd04-6af6552cd79a/Nail-logo-1.png" 
                alt="The Nail Bakery" 
                className="w-12 h-12 object-contain"
              />
              <h3 className="text-2xl font-bold bg-gradient-to-r from-pink-400 to-purple-400 bg-clip-text text-transparent">
                The Nail Bakery
              </h3>
            </div>
            <p className="text-gray-400 mb-6 max-w-md">
              Where artistry meets luxury. Experience premium nail care services in a serene, welcoming environment designed for your comfort and style.
            </p>
            <div className="flex gap-4">
              <a href="#" className="w-10 h-10 bg-gradient-to-r from-pink-500 to-purple-600 rounded-full flex items-center justify-center hover:scale-110 transition-transform">
                <Instagram className="w-5 h-5" />
              </a>
              <a href="#" className="w-10 h-10 bg-gradient-to-r from-pink-500 to-purple-600 rounded-full flex items-center justify-center hover:scale-110 transition-transform">
                <Facebook className="w-5 h-5" />
              </a>
            </div>
          </div>
          
          {/* Contact Info */}
          <div>
            <h4 className="text-lg font-semibold mb-4 text-pink-400">Contact Us</h4>
            <div className="space-y-3">
              <div className="flex items-center gap-3 text-gray-400">
                <MapPin className="w-5 h-5 text-pink-400" />
                <span>123 Beauty Street<br />Your City, State 12345</span>
              </div>
              <div className="flex items-center gap-3 text-gray-400">
                <Phone className="w-5 h-5 text-pink-400" />
                <span>(555) 123-4567</span>
              </div>
              <div className="flex items-center gap-3 text-gray-400">
                <Mail className="w-5 h-5 text-pink-400" />
                <span>hello@thenailbakery.com</span>
              </div>
            </div>
          </div>
          
          {/* Hours */}
          <div>
            <h4 className="text-lg font-semibold mb-4 text-pink-400">Hours</h4>
            <div className="space-y-2 text-gray-400">
              <div className="flex items-center gap-2">
                <Clock className="w-4 h-4 text-pink-400" />
                <span className="text-sm">Business Hours</span>
              </div>
              <div className="text-sm">
                <div>Mon - Fri: 9:00 AM - 7:00 PM</div>
                <div>Saturday: 9:00 AM - 6:00 PM</div>
                <div>Sunday: 10:00 AM - 5:00 PM</div>
              </div>
            </div>
          </div>
        </div>
        
        {/* Bottom Bar */}
        <div className="border-t border-gray-800 mt-12 pt-8 text-center text-gray-400">
          <p>&copy; 2024 The Nail Bakery. All rights reserved.</p>
        </div>
      </div>
    </footer>
  );
}