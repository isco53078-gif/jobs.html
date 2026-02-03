<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kenya Job & Attachment Portal 2026</title>
    <style>
        :root { --pro-blue: #1d3557; --kenya-red: #e63946; --gold: #ffc300; --light: #f1faee; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #f0f2f5; margin: 0; color: #333; }
        
        .top-nav { background: var(--pro-blue); color: white; padding: 15px; text-align: center; font-weight: bold; }
        header { background: white; padding: 30px 20px; text-align: center; border-bottom: 4px solid var(--kenya-red); }
        
        .container { max-width: 900px; margin: 20px auto; padding: 10px; }
        
        .job-card { background: white; margin-bottom: 15px; border-radius: 10px; padding: 20px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); border-left: 5px solid var(--pro-blue); }
        .job-title { color: var(--pro-blue); margin: 0 0 10px 0; font-size: 1.3em; }
        .tag { background: #e1e8f0; padding: 5px 10px; border-radius: 5px; font-size: 0.8em; font-weight: bold; margin-right: 5px; }
        
        .lock-btn { display: block; width: 100%; background: var(--kenya-red); color: white; padding: 15px; text-align: center; text-decoration: none; border-radius: 8px; margin-top: 15px; font-weight: bold; border: none; cursor: pointer; }

        /* Payment Modal */
        .modal { display: none; position: fixed; z-index: 2000; left: 0; top: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.9); }
        .modal-content { background: white; margin: 10% auto; padding: 30px; width: 85%; max-width: 450px; border-radius: 20px; text-align: center; }
        .mpesa-box { border: 2px dashed #28a745; padding: 15px; border-radius: 10px; margin: 20px 0; background: #f8fff9; }
    </style>
</head>
<body>

<div class="top-nav">🇰🇪 OFFICIAL KENYAN ATTACHMENT & JOB HUB</div>

<header>
    <h1>Latest Opportunities</h1>
    <p>Find Attachments, Internships, and Full-time Jobs</p>
</header>

<div class="container">
    
    <div class="job-card">
        <h2 class="job-title">ICT Internship / Attachment</h2>
        <span class="tag">Nairobi / Remote</span> <span class="tag">Government Agency</span>
        <p>Seeking 5 Attachment students for IT Support and Web Maintenance.</p>
        <button class="lock-btn" onclick="unlockJob()">View Email & Apply Now</button>
    </div>

    <div class="job-card">
        <h2 class="job-title">Data Entry Clerk (20 Vacancies)</h2>
        <span class="tag">Nationwide</span> <span class="tag">Private Sector</span>
        <p>Open for Diploma and Degree holders. Immediate start.</p>
        <button class="lock-btn" onclick="unlockJob()">View Email & Apply Now</button>
    </div>

    <div class="job-card">
        <h2 class="job-title">Customer Service Representative</h2>
        <span class="tag">Mombasa/Kisumu</span> <span class="tag">Entry Level</span>
        <p>Assisting in client relations. Training provided.</p>
        <button class="lock-btn" onclick="unlockJob()">View Email & Apply Now</button>
    </div>

</div>

<div id="payModal" class="modal">
    <div class="modal-content">
        <h2 style="color:var(--kenya-red)">⚠️ Access Restricted</h2>
        <p>To view the employer's email and contact person, follow these steps:</p>
        
        <div class="mpesa-box">
            <strong>STEP 1: PAY ACCESS FEE</strong><br>
            Send <b>20 KES</b> to M-PESA:<br>
            <b style="font-size: 1.4em; color: #28a745;">0746939408</b><br>
            (Name: ISCOTECH ACADEMY)
        </div>

        <p><strong>STEP 2: VERIFY SESSION</strong></p>
        <button class="lock-btn" style="background:#28a745" onclick="triggerMoney()">Click to Verify & Show Details</button>
        
        <p style="font-size: 0.8em; margin-top: 15px; color: #777;">Once verified, the contact details will appear below. Questions? isco53078@gmail.com</p>
    </div>
</div>

<script>
    function unlockJob() {
        document.getElementById("payModal").style.display = "block";
    }

    function triggerMoney() {
        // Opens your Monetag SmartLink (You get paid in Dollars!)
        window.open("https://otieu.com/4/10560010", "_blank");
        
        // After they see the ad, you can show a success message
        alert("Verification started. Please send the 20/- M-PESA and wait for the confirmation SMS to finalize your application.");
    }

    // Close modal if clicking outside
    window.onclick = function(event) {
        if (event.target == document.getElementById("payModal")) {
            document.getElementById("payModal").style.display = "none";
        }
    }
</script>

</body>
</html>
# jobs.html
