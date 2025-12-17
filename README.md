<!-- Customer Support Section -->
<section id="support" class="bg-light">
    <div class="container">
        <h1>Customer Support Center</h1>
        <p class="lead">Need help or have questions? Reach out to us!</p>

        <!-- Contact Info Cards -->
        <div class="row g-4">
            <!-- Email Support -->
            <div class="col-md-4">
                <div class="card p-3 text-center">
                    <i class="bi bi-envelope-fill" style="font-size:2rem; color:#1a237e;"></i>
                    <h3 class="mt-2">Email Support</h3>
                    <p>Contact me via email for any inquiries or support.</p>
                    <a href="mailto:Angelcutino30@gmail.com" class="btn btn-primary">Email Me</a>
                </div>
            </div>

            <!-- Website/Resources -->
            <div class="col-md-4">
                <div class="card p-3 text-center">
                    <i class="bi bi-globe2" style="font-size:2rem; color:#1a237e;"></i>
                    <h3 class="mt-2">Website</h3>
                    <p>Visit my website for FAQs, blog posts, and more information.</p>
                    <a href="https://29aperez4.github.io" class="btn btn-success" target="_blank">Go to Website</a>
                </div>
            </div>

            <!-- Social Media Support -->
            <div class="col-md-4">
                <div class="card p-3 text-center">
                    <i class="bi bi-instagram" style="font-size:2rem; color:#1a237e;"></i>
                    <h3 class="mt-2">Social Media</h3>
                    <p>Reach out via Instagram for quick messages and updates.</p>
                    <a href="https://instagram.com/cutino20" class="btn btn-danger" target="_blank">Instagram</a>
                </div>
            </div>
        </div>

        <!-- Support Form -->
        <div class="card mt-5 p-4">
            <h3>Send a Message</h3>
            <p>If you have a question or issue, fill out the form below:</p>
            <form action="mailto:Angelcutino30@gmail.com" method="post" enctype="text/plain">
                <div class="mb-3">
                    <label for="name" class="form-label">Name</label>
                    <input type="text" class="form-control" id="name" name="Name" placeholder="Your Name" required>
                </div>
                <div class="mb-3">
                    <label for="email" class="form-label">Email</label>
                    <input type="email" class="form-control" id="email" name="Email" placeholder="Your Email" required>
                </div>
                <div class="mb-3">
                    <label for="message" class="form-label">Message</label>
                    <textarea class="form-control" id="message" name="Message" rows="4" placeholder="Your message here..." required></textarea>
                </div>
                <button type="submit" class="btn btn-primary">Send Message</button>
            </form>
        </div>

        <!-- Back to Home Button -->
        <div class="text-center mt-4">
            <button class="btn btn-secondary back-home-btn" data-target="home">Back to Home</button>
        </div>
    </div>
</section>
