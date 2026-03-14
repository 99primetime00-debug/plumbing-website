import { Card, CardContent } from "@/components/ui/card";

            <div>
              <h3 className="text-xl font-semibold mb-3">1. Call or Request Quote</h3>
              <p>Tell us about your plumbing problem and schedule service.</p>
            </div>

            <div>
              <h3 className="text-xl font-semibold mb-3">2. Expert Inspection</h3>
              <p>Our plumber diagnoses the issue and explains the solution.</p>
            </div>

            <div>
              <h3 className="text-xl font-semibold mb-3">3. Fast Repair</h3>
              <p>We fix the problem quickly and make sure everything works perfectly.</p>
            </div>

          </div>
        </div>
      </section>

      {/* REVIEWS */}
      <section id="reviews" className="py-24 px-6 bg-white">
        <h2 className="text-4xl font-bold text-center mb-16">Customer Reviews</h2>

        <div className="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">

          <Card className="rounded-2xl shadow-md">
            <CardContent className="p-6">
              <p>"They fixed our leaking water heater the same day we called."</p>
              <p className="mt-4 font-semibold">– Sarah M.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-md">
            <CardContent className="p-6">
              <p>"Best plumber we've used. Honest pricing and fast service."</p>
              <p className="mt-4 font-semibold">– David R.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-md">
            <CardContent className="p-6">
              <p>"Saved our restaurant after a pipe burst overnight."</p>
              <p className="mt-4 font-semibold">– Lisa K.</p>
            </CardContent>
          </Card>

        </div>
      </section>

      {/* CONTACT */}
      <section id="contact" className="bg-blue-600 text-white py-24 px-6">
        <div className="max-w-3xl mx-auto text-center">
          <h2 className="text-4xl font-bold mb-6">Request a Free Estimate</h2>
          <p className="mb-10">Fill out the form and our team will contact you shortly.</p>

          <div className="grid gap-4">
            <Input placeholder="Name" className="bg-white text-black" />
            <Input placeholder="Phone" className="bg-white text-black" />
            <Input placeholder="Email" className="bg-white text-black" />
            <Textarea placeholder="Describe your plumbing issue" className="bg-white text-black" />

            <Button className="text-lg py-6 rounded-2xl">
              Request Estimate
            </Button>
          </div>
        </div>
      </section>

      {/* FOOTER */}
      <footer className="bg-slate-900 text-slate-300 py-12 text-center">
        <p className="font-semibold">RiverFlow Plumbing</p>
        <p>(555) 231‑8472</p>
        <p className="mt-2">Serving residential & commercial plumbing needs</p>
        <p className="text-sm mt-6">© 2026 RiverFlow Plumbing. All rights reserved.</p>
      </footer>

    </div>
  );
}
