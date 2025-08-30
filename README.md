# Brendan-Sales-Page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Stop Burning Cash On Ads - The Ecommerce Academy</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        html, body {
            overflow-x: hidden;
        }
        
        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background: #fff;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }
        
        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 4rem 0;
            text-align: center;
        }
        
        .preheader {
            font-size: 1rem;
            margin-bottom: 1rem;
            opacity: 0.9;
        }
        
        .hero h1 {
            font-size: 3.5rem;
            font-weight: bold;
            margin-bottom: 1.5rem;
            line-height: 1.1;
        }
        
        .hero .subheader {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            opacity: 0.95;
        }
        
        .vsl-container {
            position: relative;
            background: #000;
            border-radius: 15px;
            max-width: 600px;
            margin: 2rem auto;
            overflow: hidden;
            cursor: pointer;
            transition: transform 0.3s ease;
        }
        
        .vsl-container:hover {
            transform: scale(1.02);
        }
        
        .vsl-thumbnail {
            width: 100%;
            height: 300px;
            background: linear-gradient(45deg, #1a1a1a, #333);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }
        
        .play-button {
            width: 80px;
            height: 80px;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            color: #667eea;
            position: relative;
        }
        
        .play-button:before {
            content: "▶";
            margin-left: 5px;
        }
        
        .cta-primary {
            background: #ff6b6b;
            color: white;
            padding: 1.2rem 3rem;
            font-size: 1.2rem;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            margin-top: 2rem;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .cta-primary:hover {
            background: #ff5252;
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(255, 107, 107, 0.3);
        }
        
        .section {
            padding: 4rem 0;
        }
        
        .section-dark {
            background: #f8f9fa;
        }
        
        .section h2 {
            font-size: 2.5rem;
            margin-bottom: 2rem;
            text-align: center;
            color: #333;
        }
        
        .problem-content, .story-content, .solution-content {
            max-width: 800px;
            margin: 0 auto;
            font-size: 1.1rem;
            line-height: 1.8;
        }
        
        .problem-content p, .story-content p, .solution-content p {
            margin-bottom: 1.5rem;
        }
        
        .highlight {
            background: #fff3cd;
            padding: 0.2rem 0.5rem;
            border-radius: 3px;
            font-weight: bold;
        }
        
        .testimonial {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            margin: 2rem auto;
            max-width: 600px;
            text-align: center;
        }
        
        .testimonial-text {
            font-style: italic;
            font-size: 1.1rem;
            margin-bottom: 1rem;
        }
        
        .testimonial-author {
            font-weight: bold;
            color: #667eea;
        }
        
        .bullets {
            list-style: none;
            max-width: 800px;
            margin: 2rem auto;
        }
        
        .bullets li {
            margin-bottom: 1.5rem;
            padding-left: 2rem;
            position: relative;
            font-size: 1.1rem;
        }
        
        .bullets li:before {
            content: "✓";
            position: absolute;
            left: 0;
            color: #28a745;
            font-weight: bold;
            font-size: 1.2rem;
        }
        
        .offer-box {
            background: linear-gradient(135deg, #28a745, #20c997);
            color: white;
            padding: 3rem;
            border-radius: 15px;
            text-align: center;
            margin: 2rem auto;
            max-width: 700px;
        }
        
        .offer-box h3 {
            font-size: 2rem;
            margin-bottom: 1rem;
        }
        
        .guarantee {
            background: #e8f5e8;
            border: 2px solid #28a745;
            padding: 2rem;
            border-radius: 10px;
            text-align: center;
            margin: 2rem auto;
            max-width: 600px;
        }
        
        .faq {
            max-width: 800px;
            margin: 0 auto;
        }
        
        .faq-item {
            margin-bottom: 2rem;
            border: 1px solid #eee;
            border-radius: 10px;
            padding: 1.5rem;
        }
        
        .faq-question {
            font-weight: bold;
            font-size: 1.2rem;
            margin-bottom: 1rem;
            color: #667eea;
        }
        
        .faq-answer {
            font-size: 1rem;
            line-height: 1.7;
        }
        
        @media (max-width: 1024px) {
            .container {
                padding: 0 1.5rem;
            }
            
            .hero h1 {
                font-size: 2.8rem;
            }
            
            .section h2 {
                font-size: 2.2rem;
            }
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 0 1rem;
            }
            
            .hero {
                padding: 3rem 0;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .hero .subheader {
                font-size: 1.1rem;
            }
            
            .section {
                padding: 3rem 0;
            }
            
            .section h2 {
                font-size: 1.8rem;
            }
            
            .vsl-thumbnail {
                height: 200px;
            }
            
            .play-button {
                width: 60px;
                height: 60px;
                font-size: 1.5rem;
            }
            
            .cta-primary {
                padding: 1rem 2rem;
                font-size: 1rem;
            }
            
            .offer-box, .testimonial, .guarantee {
                padding: 2rem 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- HERO SECTION -->
    <section class="hero">
        <div class="container">
            <div class="preheader">For Ecommerce Store Owners Burning Cash On Ads With Poor ROAS...</div>
            
            <h1>Get Your Complete Ecommerce Operating System™ That Turns Chaos Into $200K+ Months</h1>
            
            <div class="subheader">Finally... a proven strategy that gets you profitable ROAS without the guesswork, course-hopping, or endless trial-and-error</div>
            
            <div class="vsl-container">
                <div class="vsl-thumbnail">
                    <div class="play-button"></div>
                </div>
            </div>
            
            <button class="cta-primary">APPLY NOW - LIMITED SPOTS</button>
        </div>
    </section>

    <!-- PROBLEM IDENTIFICATION -->
    <section class="section">
        <div class="container">
            <h2>You're Stuck in the Expensive Guessing Game...</h2>
            
            <div class="problem-content">
                <p>You're throwing money at Meta ads... watching your ROAS tank.</p>
                
                <p>You've bought course after course, implemented "a few things"... but the results just aren't there.</p>
                
                <p>Right now you're <span class="highlight">juggling 15 tools, 100 ideas, and have ZERO clarity</span> on what actually moves the needle.</p>
                
                <p>You wake up every morning wondering if today's the day you finally crack the code... or if you're just burning through your budget again.</p>
                
                <p>Here's what keeps happening:</p>
                
                <p>• You launch a "proven" Meta campaign... crickets.</p>
                <p>• You optimize your product pages... conversion stays flat.</p>
                <p>• You send more emails... but they just annoy people.</p>
                
                <p>Meanwhile, your competitors seem to be scaling effortlessly while you're stuck in this expensive hamster wheel.</p>
                
                <p>But what if I told you there's a completely different approach that eliminates the guesswork entirely?</p>
            </div>
        </div>
    </section>

    <!-- ORIGIN STORY -->
    <section class="section section-dark">
        <div class="container">
            <h2>How I Went From $50K Debt to Building The System That Changes Everything</h2>
            
            <div class="story-content">
                <p>Three years ago, I was exactly where you are now.</p>
                
                <p>I had a "successful" Shopify store doing $30K/month... but I was barely breaking even.</p>
                
                <p>I was spending $18K on ads just to make $25K in revenue. The math was killing me.</p>
                
                <p>I tried everything: hired agencies, bought every course, followed every "guru"...</p>
                
                <p>Nothing worked because <span class="highlight">every solution was treating symptoms, not the disease</span>.</p>
                
                <p>Then I had a breakthrough conversation with a 7-figure store owner who showed me something that changed everything...</p>
                
                <p>He didn't focus on tactics. He had a complete SYSTEM.</p>
                
                <p>Every part of his business worked together: his ads fed his email list, his emails increased customer value, his site optimizations boosted conversion...</p>
                
                <p>It wasn't magic. It was strategic integration.</p>
                
                <p>That's when I realized: <strong>The problem isn't your tactics. It's that your tactics aren't working TOGETHER.</strong></p>
            </div>
        </div>
    </section>

    <!-- SOLUTION REVELATION -->
    <section class="section">
        <div class="container">
            <h2>Introducing The Ecommerce Operating System™</h2>
            
            <div class="solution-content">
                <p>Forget everything you've been taught about "optimizing" individual pieces of your business.</p>
                
                <p><strong>The Ecommerce Operating System™</strong> is the first complete framework that integrates every part of your business into one profit-generating machine.</p>
                
                <p>Instead of guessing which lever to pull next, you follow a proven roadmap customized to YOUR store's metrics.</p>
                
                <p>Here's how it works:</p>
                
                <ul class="bullets">
                    <li><strong>Strategic Integration:</strong> Every tactic works together to compound results → You stop wasting money on conflicting strategies → You become the store owner who always knows the next right move</li>
                    
                    <li><strong>Personalized Roadmap:</strong> Custom strategy based on YOUR numbers, not generic advice → You skip the trial-and-error phase → You become someone who makes data-driven decisions with confidence</li>
                    
                    <li><strong>1:1 Mentorship:</strong> Direct access to experts who've scaled stores to 7+ figures → You never get stuck wondering "what now?" → You become the entrepreneur who has a team of advisors in their corner</li>
                    
                    <li><strong>Complete Curriculum:</strong> Paid ads, email marketing, site optimization, order value increases - all in one place → You stop course-hopping and start implementing → You become the business owner with a complete skill set</li>
                    
                    <li><strong>Live Implementation:</strong> Daily classes and community support → You never implement alone → You become part of an elite group of successful ecommerce operators</li>
                </ul>
                
                <p>The result? Stores in our system average 30-40% of their revenue from automated email sequences... while their ROAS consistently stays above 4:1.</p>
            </div>
            
            <div class="testimonial">
                <div class="testimonial-text">"I was spending $8K/month on ads with terrible ROAS. Three months with the Operating System and I'm doing $45K months with 35% profit margins. The roadmap eliminated all the guesswork."</div>
                <div class="testimonial-author">- Sarah M., Skincare Brand</div>
            </div>
        </div>
    </section>

    <!-- PRODUCT INTRODUCTION -->
    <section class="section section-dark">
        <div class="container">
            <h2>Everything You Get Inside The Academy</h2>
            
            <div class="solution-content">
                <p>This isn't another video course you'll never finish.</p>
                
                <p>The Ecommerce Academy is a complete done-WITH-you system that gives you everything you need to scale:</p>
                
                <ul class="bullets">
                    <li><strong>The Complete Operating System Modules:</strong> Paid ads that actually convert, email sequences driving 20-30% of monthly sales, social media that builds your brand, site optimization that increases AOV → No more scattered tactics → You become the store owner with a complete, integrated strategy</li>
                    
                    <li><strong>Your Personal Roadmap:</strong> Custom 90-day plan based on your store's current metrics and goals → No more wondering what to do next → You become someone who executes with laser focus</li>
                    
                    <li><strong>1:1 Mentor Support:</strong> Direct access to mentors who've personally scaled 7-figure stores → Never get stuck on implementation → You become the entrepreneur who has expert guidance on demand</li>
                    
                    <li><strong>Daily Live Classes:</strong> Real-time training and Q&A sessions → Learn from live examples and get immediate answers → You become part of an exclusive group getting cutting-edge strategies first</li>
                    
                    <li><strong>Private Community:</strong> Network with other serious store owners who are scaling → Share wins, get feedback, find collaboration opportunities → You become connected to a powerful network of successful entrepreneurs</li>
                    
                    <li><strong>Tools & Templates:</strong> Copy-paste email sequences, ad templates, optimization checklists → Skip the creation phase and start implementing → You become the operator who has proven assets at your fingertips</li>
                    
                    <li><strong>Monthly Updates:</strong> New modules added every month based on what's working now → Stay ahead of algorithm changes and market shifts → You become the business owner who's always using current strategies</li>
                </ul>
                
                <p>Compare that to buying separate courses for ads ($997), email marketing ($497), conversion optimization ($797), plus hiring coaches ($2000/month)...</p>
                
                <p>You'd spend $5,000+ and STILL not have an integrated system.</p>
            </div>
        </div>
    </section>

    <!-- OFFER STRUCTURE -->
    <section class="section">
        <div class="container">
            <h2>Here's How To Get Started Today</h2>
            
            <div class="offer-box">
                <h3>The Ecommerce Academy</h3>
                <p><strong>Complete Access to The Operating System™</strong></p>
                <p>Personal roadmap + 1:1 mentorship + live classes + private community + all modules + monthly updates</p>
                <p>This is a done-WITH-you program, not a DIY course</p>
                <button class="cta-primary">APPLY NOW - SPOTS FILLING FAST</button>
            </div>
            
            <div class="guarantee">
                <h3>🛡️ 90-Day Growth Guarantee</h3>
                <p><strong>If you don't see measurable growth in your ROAS and revenue within 90 days, you continue free until you do.</strong></p>
                <p>We're so confident in The Operating System™ that we'll keep working with you at no charge until you get results.</p>
            </div>
            
            <div class="solution-content" style="text-align: center; margin-top: 3rem;">
                <p><strong>Fair warning:</strong> We only accept 25 new members per month.</p>
                
                <p>Why? Because each member gets personalized attention. We're not running a mass-market course here.</p>
                
                <p>If you're tired of burning cash on ads that don't work...</p>
                
                <p>If you want a proven system instead of another tactics course...</p>
                
                <p>If you're ready to stop guessing and start scaling...</p>
                
                <button class="cta-primary" style="margin-top: 2rem;">APPLY FOR YOUR SPOT NOW</button>
            </div>
        </div>
    </section>

    <!-- FAQ SECTION -->
    <section class="section section-dark">
        <div class="container">
            <h2>Questions? We've Got Answers</h2>
            
            <div class="faq">
                <div class="faq-item">
                    <div class="faq-question">Q: I've bought courses before and never finished them. How is this different?</div>
                    <div class="faq-answer">A: This isn't a course you complete alone. You get 1:1 mentorship, daily live support, and a custom roadmap. Plus, our 90-day guarantee means we keep working with you until you see results. You literally cannot fail if you show up.</div>
                </div>
                
                <div class="faq-item">
                    <div class="faq-question">Q: I'm already spending a lot on ads. Can I afford this too?</div>
                    <div class="faq-answer">A: Here's the real question: Can you afford to keep burning money on ads that don't work? Our members typically improve their ROAS by 200-300% within 60 days. The system pays for itself in saved ad spend alone.</div>
                </div>
                
                <div class="faq-item">
                    <div class="faq-question">Q: I don't have 20 hours a week. Will this work for me?</div>
                    <div class="faq-answer">A: The beauty of having a system is efficiency. Our roadmap works whether you have 2 hours a week or 2 hours a day. We show you exactly what to prioritize based on your available time and current metrics.</div>
                </div>
                
                <div class="faq-item">
                    <div class="faq-question">Q: What if I'm just starting out vs. already doing 6 figures?</div>
                    <div class="faq-answer">A: The Operating System™ scales with you. Beginners get foundation-building roadmaps, while established stores get scaling strategies. Your mentor customizes everything to your current level and goals.</div>
                </div>
                
                <div class="faq-item">
                    <div class="faq-question">Q: How quickly can I expect to see results?</div>
                    <div class="faq-answer">A: Most members see improved ad performance within 2-3 weeks and significant revenue increases within 60 days. But remember: we guarantee results within 90 days or you continue free until you get them.</div>
                </div>
            </div>
            
            <div style="text-align: center; margin-top: 3rem;">
                <p style="font-size: 1.2rem; margin-bottom: 2rem;">Ready to stop burning cash and start building a real business?</p>
                <button class="cta-primary">APPLY NOW - ONLY 25 SPOTS THIS MONTH</button>
            </div>
        </div>
    </section>
    
    <script>
        // Simple click handler for CTA buttons
        document.querySelectorAll('.cta-primary').forEach(button => {
            button.addEventListener('click', function() {
                // Replace with actual application URL
                window.open('https://apply.ecomacademy.com', '_blank');
            });
        });
        
        // VSL click handler
        document.querySelector('.vsl-container').addEventListener('click', function() {
            // Replace with actual video URL
            window.open('https://video.ecomacademy.com', '_blank');
        });
    </script>
</body>
</html>
