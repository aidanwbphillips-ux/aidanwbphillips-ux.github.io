# aidanwbphillips-ux.github.io
# A website to attract young minds to study and pursue economics to the next level 
export default function EconFutureNewsSite() {
        </div>
      </section>

      {/* About Section */}
      <section className="max-w-7xl mx-auto px-6 py-24 grid lg:grid-cols-2 gap-16 items-center">
        <div>
          <h3 className="text-4xl font-black leading-tight">
            Inspiring the Next Generation of Economists
          </h3>

          <p className="mt-6 text-lg text-slate-600 leading-relaxed">
            EconJournal was built to make economics approachable, exciting, and
            relevant to students and young professionals.
          </p>

          <p className="mt-4 text-lg text-slate-600 leading-relaxed">
            From finance and startups to politics and AI, economics helps
            explain the forces shaping our future.
          </p>
        </div>

        <div className="rounded-[2rem] border border-slate-200 p-10 bg-slate-50">
          <h4 className="text-2xl font-bold">Latest Topics</h4>

          <div className="mt-8 space-y-5">
            {latestArticles.map((item, index) => (
              <div
                key={index}
                className="flex items-center justify-between border-b border-slate-200 pb-4"
              >
                <span className="font-medium">{item}</span>
                <span className="text-slate-400">→</span>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Newsletter CTA */}
      <section className="max-w-5xl mx-auto px-6 py-12">
        <div className="rounded-[2.5rem] bg-black text-white px-8 py-20 text-center">
          <h3 className="text-4xl lg:text-5xl font-black leading-tight">
            Stay Ahead of the Future Economy
          </h3>

          <p className="mt-6 text-slate-300 text-lg max-w-2xl mx-auto leading-relaxed">
            Weekly insights, economic news, and career inspiration delivered to
            ambitious young thinkers.
          </p>

          <div className="mt-10 flex flex-col sm:flex-row gap-4 justify-center max-w-xl mx-auto">
            <input
              type="email"
              placeholder="Enter your email"
              className="flex-1 px-5 py-4 rounded-2xl bg-white text-black outline-none"
            />

            <button className="px-6 py-4 rounded-2xl bg-white text-black font-bold hover:opacity-90 transition">
              Join Free
            </button>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="max-w-7xl mx-auto px-6 py-10 mt-16 border-t border-slate-200 flex flex-col md:flex-row items-center justify-between gap-4 text-sm text-slate-500">
        <div>© 2026 EconJournal</div>

        <div className="flex items-center gap-6">
          <a href="#" className="hover:text-black transition">
            Twitter
          </a>
          <a href="#" className="hover:text-black transition">
            LinkedIn
          </a>
          <a href="#" className="hover:text-black transition">
            Contact
          </a>
        </div>
      </footer>
    </div>
  );
}
