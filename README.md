<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>কূঁড়েঘর - অনলাইন ভূমি সেবা</title>
    <style>
        body { font-family: 'Arial', sans-serif; margin: 0; padding: 0; background-color: #f4f7f6; text-align: center; color: #333; }
        header { background: #1e7e34; color: white; padding: 40px 20px; }
        header h1 { margin: 0; font-size: 3.5rem; }
        header p { font-size: 1.2rem; margin-top: 10px; opacity: 0.9; }
        .service-title { background: #ffc107; padding: 15px; font-size: 1.8rem; font-weight: bold; margin-bottom: 20px; }
        
        .menu-container { display: flex; flex-direction: column; align-items: center; gap: 15px; padding: 20px; }
        .btn { width: 90%; max-width: 400px; padding: 15px; font-size: 1.2rem; border: none; border-radius: 8px; cursor: pointer; transition: 0.3s; font-weight: bold; text-decoration: none; display: inline-block; }
        .btn-main { background: #28a745; color: white; }
        .btn-main:hover { background: #218838; }
        
        .modal { display: none; position: fixed; z-index: 1; left: 0; top: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6); overflow-y: auto; }
        .modal-content { background: white; margin: 10% auto; padding: 20px; width: 85%; max-width: 500px; border-radius: 10px; text-align: left; }
        .close { float: right; font-size: 28px; font-weight: bold; cursor: pointer; }
        
        input, select { width: 100%; padding: 10px; margin: 10px 0; border: 1px solid #ccc; border-radius: 5px; box-sizing: border-box; }
        .bkash-box { background: #e2136e; color: white; padding: 15px; border-radius: 8px; margin-bottom: 15px; text-align: center; }
        .wa-btn { background: #25d366; color: white; border: none; width: 100%; padding: 12px; border-radius: 5px; font-weight: bold; cursor: pointer; font-size: 1rem; }
    </style>
</head>
<body>

<header>
    <h1>কূঁড়েঘর</h1>
    <p>ডুমুরিয়া বাস স্ট্যান্ড, ডুমুরিয়া বাজার, খুলনা</p>
</header>

<div class="service-title">অনলাইন ভূমি সেবা</div>

<div class="menu-container">
    <button class="btn btn-main" onclick="openModal('mutation')">১. মিউটেশন</button>
    <button class="btn btn-main" onclick="openModal('khotiyan')">২. অনলাইন খতিয়ান</button>
    <button class="btn btn-main" onclick="openModal('certified')">৩. সার্টিফাইড খতিয়ান</button>
    <button class="btn btn-main" onclick="openModal('tax')">৪. ভূমি উন্নয়ন কর</button>
    <a href="tel:01400307744" class="btn btn-main">৫. দলিল লেখা (কল করুন)</a>
</div>

<div id="mutation" class="modal">
    <div class="modal-content">
        <span class="close" onclick="closeModal('mutation')">&times;</span>
        <h3>মিউটেশন সেবা</h3>
        <div class="bkash-box">
            ১নং: ফি পরিশোধ করুন ৫০০ টাকা <br> 
            বিকাশ (পার্সোনাল): <strong>০১৪০০৩০৭৭৪৪</strong> <br>
            <a href="tel:*247#" style="color: yellow;">বিকাশ অ্যাপ বা *২৪৭# ডায়াল করুন</a>
        </div>
        <label>২নং: প্রয়োজনীয় তথ্য ও TrxID দিন:</label>
        <input type="text" id="m_trx" placeholder="বিকাশ ট্রানজেকশন নাম্বার (TrxID)">
        <p style="font-size: 12px; color: gray;">*কাগজপত্রের স্ক্যান কপি এর পরের ধাপে WhatsApp-এ দিবেন।</p>
        <button class="wa-btn" onclick="sendWA('মিউটেশন আবেদন। TrxID: ' + document.getElementById('m_trx').value)">WhatsApp এ জমা দিন</button>
    </div>
</div>

<div id="khotiyan" class="modal">
    <div class="modal-content">
        <span class="close" onclick="closeModal('khotiyan')">&times;</span>
        <h3>অনলাইন খতিয়ান</h3>
        <div class="bkash-box">ফি: ১৫০ টাকা | বিকাশ: ০১৪০০৩০৭৭৪৪</div>
        <input type="text" id="k_mouza" placeholder="মৌজার নাম">
        <input type="text" id="k_no" placeholder="খতিয়ান নাম্বার">
        <input type="text" id="k_trx" placeholder="বিকাশ TrxID">
        <button class="wa-btn" onclick="sendWA('অনলাইন খতিয়ান। মৌজা: ' + document.getElementById('k_mouza').value + ', খতিয়ান: ' + document.getElementById('k_no').value + ', TrxID: ' + document.getElementById('k_trx').value)">WhatsApp এ পাঠান</button>
    </div>
</div>

<div id="certified" class="modal">
    <div class="modal-content">
        <span class="close" onclick="closeModal('certified')">&times;</span>
        <h3>সার্টিফাইড খতিয়ান</h3>
        <div class="bkash-box">ফি: ৩০০ টাকা | বিকাশ: ০১৪০০৩০৭৭৪৪</div>
        <input type="text" id="c_mouza" placeholder="মৌজার নাম">
        <input type="text" id="c_no" placeholder="খতিয়ান নাম্বার">
        <input type="text" id="c_trx" placeholder="বিকাশ TrxID">
        <button class="wa-btn" onclick="sendWA('সার্টিফাইড খতিয়ান। মৌজা: ' + document.getElementById('c_mouza').value + ', খতিয়ান: ' + document.getElementById('c_no').value + ', TrxID: ' + document.getElementById('c_trx').value)">WhatsApp এ পাঠান</button>
    </div>
</div>

<div id="tax" class="modal">
    <div class="modal-content">
        <span class="close" onclick="closeModal('tax')">&times;</span>
        <h3>ভূমি উন্নয়ন কর</h3>
        <input type="text" id="t_mouza" placeholder="মৌজার নাম">
        <input type="text" id="t_phone" placeholder="নিবন্ধীত মোবাইল নাম্বার">
        <button class="wa-btn" onclick="sendWA('ভূমি উন্নয়ন কর। মৌজা: ' + document.getElementById('t_mouza').value + ', নিবন্ধীত মোবাইল: ' + document.getElementById('t_phone').value)">WhatsApp এ পাঠান</button>
    </div>
</div>

<script>
    function openModal(id) { document.getElementById(id).style.display = "block"; }
    function closeModal(id) { document.getElementById(id).style.display = "none"; }
    function sendWA(msg) {
        var phone = "8801400307744";
        var url = "https://wa.me/" + phone + "?text=" + encodeURIComponent(msg);
        window.open(url, '_blank');
    }
    window.onclick = function(event) {
        if (event.target.className === 'modal') { event.target.style.display = "none"; }
    }
</script>

</body>
</html>
