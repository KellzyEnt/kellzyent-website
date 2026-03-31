/*
README - KellzyEnt Website
==========================

Overview:
This is a React-based website for KellzyEnt (Pty) Ltd, a South African business offering sound system rentals, event hosting, and supply-on-demand services.

Features:
- Modern responsive design
- Services section (Sound, Events, Supply)
- Contact form
- Direct phone & email display
- Call-to-action sections for lead generation

Business Info:
- Phone: 075 483 6608
- Email: kellzyentertainment@gmail.com
- Target Market: 21+ individuals, events, festivals

How to Run Locally:
1. Install Node.js
2. Install dependencies:
   npm install
3. Start development server:
   npm run dev

How to Deploy (Recommended: Vercel):
1. Push project to GitHub
2. Connect GitHub to Vercel
3. Click Deploy

Customizations:
- Edit services in the Services section
- Update contact info in Contact section
- Add WhatsApp link for better conversions

Future Improvements:
- Add pricing packages
- Add WhatsApp chat button
- Add real event images
- Add testimonials section

Author:
KellzyEnt Website Setup by ChatGPT
*/

import React from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { Phone, Mail, Music, Speaker, Truck } from "lucide-react";

export default function KellzyEntWebsite() {
  return (
    <div className="min-h-screen bg-white text-gray-900">
      {/* Navbar */}
      <nav className="flex justify-between items-center p-6 shadow-md">
        <h1 className="text-xl font-bold">KellzyEnt</h1>
        <div className="space-x-4">
          <a href="#services">Services</a>
          <a href="#about">About</a>
          <a href="#contact">Contact</a>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="text-center py-20 px-6 bg-gray-100">
        <h2 className="text-4xl font-bold mb-4">
          Premium Sound & Event Services Across South Africa
        </h2>
        <p className="mb-6 text-lg max-w-2xl mx-auto">
          KellzyEnt (Pty) Ltd provides high-quality sound system rentals, event hosting, and on-demand supply services for parties, festivals, and events. We deliver nationwide.
        </p>
        <div className="flex justify-center gap-4">
          <Button className="text-lg px-6 py-3">Get a Quote</Button>
          <Button variant="outline" className="text-lg px-6 py-3">
            Call Now
          </Button>
        </div>
      </section>

      {/* Services */}
      <section id="services" className="py-16 px-6">
        <h3 className="text-3xl font-semibold text-center mb-10">
          Our Services
        </h3>
        <div className="grid md:grid-cols-3 gap-6">
          <Card className="rounded-2xl shadow">
            <CardContent className="p-6">
              <Speaker className="mb-3" />
              <h4 className="text-xl font-bold mb-2">Sound System Rentals</h4>
              <p>
                Professional sound equipment for parties, weddings, and events of any size.
              </p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow">
            <CardContent className="p-6">
              <Music className="mb-3" />
              <h4 className="text-xl font-bold mb-2">Music Festivals & Events</h4>
              <p>
                We host and manage music events featuring talented artists and unforgettable experiences.
              </p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow">
            <CardContent className="p-6">
              <Truck className="mb-3" />
              <h4 className="text-xl font-bold mb-2">Supply on Demand</h4>
              <p>
                Need something specific? We source and deliver products and services anywhere in South Africa.
              </p>
            </CardContent>
          </Card>
        </div>
      </section>

      {/* Why Choose Us */}
      <section className="py-16 px-6 bg-gray-50">
        <h3 className="text-3xl font-semibold text-center mb-10">
          Why Choose KellzyEnt?
        </h3>
        <div className="max-w-4xl mx-auto grid md:grid-cols-3 gap-6 text-center">
          <div>
            <h4 className="font-bold">Nationwide Service</h4>
            <p>We operate across all provinces in South Africa.</p>
          </div>
          <div>
            <h4 className="font-bold">Reliable Equipment</h4>
            <p>High-quality sound systems for the best experience.</p>
          </div>
          <div>
            <h4 className="font-bold">Flexible Requests</h4>
            <p>We supply and deliver based on your specific needs.</p>
          </div>
        </div>
      </section>

      {/* About */}
      <section id="about" className="py-16 px-6">
        <h3 className="text-3xl font-semibold text-center mb-6">
          About Us
        </h3>
        <p className="max-w-2xl mx-auto text-center">
          KellzyEnt (Pty) Ltd specializes in sound system rentals, event hosting, and supply-on-demand services. We serve clients aged 21+ across South Africa, helping create unforgettable experiences for parties, festivals, and special events.
        </p>
      </section>

      {/* CTA */}
      <section className="py-16 px-6 bg-gray-900 text-white text-center">
        <h3 className="text-3xl font-bold mb-4">
          Ready to Book Your Event?
        </h3>
        <p className="mb-6">
          Contact us today and let’s make your event unforgettable.
        </p>
        <Button className="text-lg px-6 py-3 bg-white text-black">
          Get Started
        </Button>
      </section>

      {/* Contact */}
      <section id="contact" className="py-16 px-6">
        <h3 className="text-3xl font-semibold text-center mb-6">
          Contact Us
        </h3>
        <div className="max-w-xl mx-auto text-center mb-6 space-y-2">
          <p className="flex items-center justify-center gap-2">
            <Phone size={16} /> 075 483 6608
          </p>
          <p className="flex items-center justify-center gap-2">
            <Mail size={16} /> kellzyentertainment@gmail.com
          </p>
        </div>

        <form className="max-w-xl mx-auto space-y-4">
          <input
            type="text"
            placeholder="Your Name"
            className="w-full p-3 border rounded-lg"
          />
          <input
            type="email"
            placeholder="Your Email"
            className="w-full p-3 border rounded-lg"
          />
          <textarea
            placeholder="Tell us what you need (event type, date, location...)"
            className="w-full p-3 border rounded-lg"
          />
          <Button className="w-full">Request Quote</Button>
        </form>
      </section>

      {/* Footer */}
      <footer className="text-center p-6 bg-gray-900 text-white">
        <p>© {new Date().getFullYear()} KellzyEnt (Pty) Ltd. All rights reserved.</p>
      </footer>
    </div>
  );
}
