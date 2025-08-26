import { Calendar, MapPin, Phone } from 'lucide-react';

export default function Hero() {
  return (
    <section className="relative overflow-hidden bg-gradient-to-br from-pink-50 via-purple-50 to-rose-50 min-h-screen flex items-center">
      {/* Background decoration */}
      <div className="absolute inset-0 bg-gradient-to-br from-pink-100/20 via-purple-100/20 to-rose-100/20"></div>
      <div className="absolute top-20 right-20 w-72 h-72 bg-pink-200/30 rounded-full blur-3xl"></div>
      <div className="absolute bottom-20 left-20 w-96 h-96 bg-purple-200/30 rounded-full blur-3xl"></div>
      
      <div className="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          {/* Left column - Text content */}
          <div className="text-center lg:text-left">
            <h1 className="text-5xl lg:text-6xl font-bold text-gray-900 mb-6 leading-tight">
              Beautiful Nails,
              <span className="block bg-gradient-to-r from-pink-600 via-purple-600 to-rose-600 bg-clip-text text-transparent">
                Crafted with Love
              </span>
            </h1>
            <p className="text-xl text-gray-700 mb-8 leading-relaxed">
              Welcome to The Nail Bakery, where artistry meets luxury. Experience premium nail care services in a serene, welcoming environment designed for your comfort and style.
            </p>
            
            {/* CTA Buttons */}
            <div className="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start mb-8">
              <button className="bg-gradient-to-r from-pink-500 to-purple-600 text-white px-8 py-4 rounded-full font-semibold text-lg shadow-lg hover:shadow-xl transform hover:scale-105 transition-all duration-200 flex items-center justify-center gap-2">
                <Calendar className="w-5 h-5" />
                Book Appointment
              </button>
              <button className="border-2 border-pink-400 text-pink-600 px-8 py-4 rounded-full font-semibold text-lg hover:bg-pink-50 transition-all duration-200">
                View Services
              </button>
            </div>
            
            {/* Contact info */}
            <div className="flex flex-col sm:flex-row gap-6 justify-center lg:justify-start text-gray-600">
              <div className="flex items-center gap-2">
                <Phone className="w-5 h-5 text-pink-500" />
                <span>(555) 123-4567</span>
              </div>
              <div className="flex items-center gap-2">
                <MapPin className="w-5 h-5 text-pink-500" />
                <span>123 Beauty St, City</span>
              </div>
            </div>
          </div>
          
          {/* Right column - Logo */}
          <div className="flex justify-center lg:justify-end">
            <div className="relative">
              <div className="absolute inset-0 bg-gradient-to-r from-pink-400/20 to-purple-400/20 rounded-full blur-2xl scale-110"></div>
              <img 
                src="https://mocha-cdn.com/0198e6e7-1a45-713a-bd04-6af6552cd79a/Nail-logo-1.png" 
                alt="The Nail Bakery Logo" 
                className="relative w-80 h-80 lg:w-96 lg:h-96 object-contain drop-shadow-2xl"
              />
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}
