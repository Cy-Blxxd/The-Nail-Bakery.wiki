import { Award, Users, Clock, Smile } from 'lucide-react';

const features = [
  {
    icon: <Award className="w-8 h-8" />,
    title: "Expert Artists",
    description: "Certified nail technicians with years of experience"
  },
  {
    icon: <Users className="w-8 h-8" />,
    title: "Personalized Care",
    description: "Tailored services to match your unique style"
  },
  {
    icon: <Clock className="w-8 h-8" />,
    title: "Quality Time",
    description: "Never rushed, always focused on perfection"
  },
  {
    icon: <Smile className="w-8 h-8" />,
    title: "Relaxing Experience",
    description: "Serene atmosphere for your comfort and peace"
  }
];

export default function About() {
  return (
    <section className="py-20 bg-gradient-to-br from-pink-50 via-purple-50 to-rose-50">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
          {/* Left column - Content */}
          <div>
            <h2 className="text-4xl lg:text-5xl font-bold text-gray-900 mb-6">
              About <span className="bg-gradient-to-r from-pink-600 to-purple-600 bg-clip-text text-transparent">The Nail Bakery</span>
            </h2>
            <p className="text-lg text-gray-700 mb-8 leading-relaxed">
              Founded with a passion for nail artistry and customer satisfaction, The Nail Bakery has been serving the community with premium nail care services. We believe that beautiful nails are not just about appearance – they're about confidence, self-expression, and feeling your absolute best.
            </p>
            <p className="text-lg text-gray-700 mb-12 leading-relaxed">
              Our team of skilled professionals combines traditional techniques with the latest trends to create stunning results that last. Every visit to The Nail Bakery is designed to be a relaxing escape from your busy day.
            </p>
            
            {/* Features Grid */}
            <div className="grid grid-cols-1 sm:grid-cols-2 gap-6">
              {features.map((feature, index) => (
                <div key={index} className="flex items-start gap-4">
                  <div className="flex-shrink-0 w-12 h-12 bg-gradient-to-r from-pink-500 to-purple-600 rounded-lg flex items-center justify-center text-white shadow-lg">
                    {feature.icon}
                  </div>
                  <div>
                    <h3 className="font-semibold text-gray-900 mb-1">{feature.title}</h3>
                    <p className="text-gray-600 text-sm">{feature.description}</p>
                  </div>
                </div>
              ))}
            </div>
          </div>
          
          {/* Right column - Image/Visual */}
          <div className="relative">
            <div className="relative bg-white rounded-2xl shadow-2xl p-8 backdrop-blur-sm">
              <div className="absolute inset-0 bg-gradient-to-br from-pink-100/50 to-purple-100/50 rounded-2xl"></div>
              <div className="relative text-center">
                <div className="w-32 h-32 mx-auto mb-6 bg-gradient-to-r from-pink-400 to-purple-600 rounded-full flex items-center justify-center shadow-xl">
                  <img 
                    src="https://mocha-cdn.com/0198e6e7-1a45-713a-bd04-6af6552cd79a/Nail-logo-1.png" 
                    alt="The Nail Bakery" 
                    className="w-24 h-24 object-contain"
                  />
                </div>
                <h3 className="text-2xl font-bold text-gray-900 mb-4">
                  Your Beauty Journey Starts Here
                </h3>
                <p className="text-gray-600 mb-6">
                  Book your appointment today and experience the difference that passionate nail artistry makes.
                </p>
                <button className="bg-gradient-to-r from-pink-500 to-purple-600 text-white px-8 py-3 rounded-full font-semibold shadow-lg hover:shadow-xl transform hover:scale-105 transition-all duration-200">
                  Schedule Consultation
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}
