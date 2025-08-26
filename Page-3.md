import { Palette, Sparkles, Heart, Star } from 'lucide-react';

const services = [
  {
    icon: <Sparkles className="w-8 h-8" />,
    title: "Classic Manicure",
    description: "Professional nail care with cuticle treatment, shaping, and classic polish application.",
    price: "From $35",
    gradient: "from-pink-500 to-rose-500"
  },
  {
    icon: <Palette className="w-8 h-8" />,
    title: "Gel Manicure",
    description: "Long-lasting gel polish that stays chip-free for up to 3 weeks with stunning shine.",
    price: "From $45",
    gradient: "from-purple-500 to-pink-500"
  },
  {
    icon: <Heart className="w-8 h-8" />,
    title: "Spa Pedicure",
    description: "Luxurious foot treatment with exfoliation, massage, and beautiful polish finish.",
    price: "From $50",
    gradient: "from-rose-500 to-purple-500"
  },
  {
    icon: <Star className="w-8 h-8" />,
    title: "Nail Art",
    description: "Custom designs and intricate nail art created by our talented artists.",
    price: "From $60",
    gradient: "from-purple-600 to-pink-600"
  }
];

export default function Services() {
  return (
    <section className="py-20 bg-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        {/* Header */}
        <div className="text-center mb-16">
          <h2 className="text-4xl lg:text-5xl font-bold text-gray-900 mb-6">
            Our <span className="bg-gradient-to-r from-pink-600 to-purple-600 bg-clip-text text-transparent">Services</span>
          </h2>
          <p className="text-xl text-gray-600 max-w-3xl mx-auto">
            Discover our range of professional nail care services, each designed to pamper and beautify your hands and feet.
          </p>
        </div>
        
        {/* Services Grid */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          {services.map((service, index) => (
            <div key={index} className="group relative bg-white rounded-2xl shadow-lg hover:shadow-2xl transition-all duration-300 overflow-hidden border border-pink-100">
              {/* Gradient background */}
              <div className={`absolute inset-0 bg-gradient-to-br ${service.gradient} opacity-0 group-hover:opacity-5 transition-opacity duration-300`}></div>
              
              <div className="relative p-8">
                {/* Icon */}
                <div className={`inline-flex items-center justify-center w-16 h-16 rounded-xl bg-gradient-to-r ${service.gradient} text-white mb-6 shadow-lg`}>
                  {service.icon}
                </div>
                
                {/* Content */}
                <h3 className="text-xl font-bold text-gray-900 mb-3 group-hover:text-gray-800 transition-colors">
                  {service.title}
                </h3>
                <p className="text-gray-600 mb-4 leading-relaxed">
                  {service.description}
                </p>
                <div className={`text-lg font-semibold bg-gradient-to-r ${service.gradient} bg-clip-text text-transparent`}>
                  {service.price}
                </div>
              </div>
            </div>
          ))}
        </div>
        
        {/* CTA */}
        <div className="text-center mt-12">
          <button className="bg-gradient-to-r from-pink-500 to-purple-600 text-white px-10 py-4 rounded-full font-semibold text-lg shadow-lg hover:shadow-xl transform hover:scale-105 transition-all duration-200">
            View All Services & Pricing
          </button>
        </div>
      </div>
    </section>
  );
}
