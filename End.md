import { Loader2 } from 'lucide-react'
import Hero from '@/react-app/components/Hero';
import Services from '@/react-app/components/Services';
import About from '@/react-app/components/About';
import Footer from '@/react-app/components/Footer';

export default function Home() {
  return (
    <div className="flex flex-col items-center justify-center min-h-screen">
      <div className="animate-spin">
        <Loader2 className="w-10 h-10" />
      </div>
    <div className="min-h-screen">
      <Hero />
      <Services />
      <About />
      <Footer />
    </div>
  );
}