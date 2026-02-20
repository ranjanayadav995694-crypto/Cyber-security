# Cyber-security
Cyber security
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cyber Security Password Checker</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: 'Poppins', sans-serif;
}

body{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background: linear-gradient(-45deg,#0f2027,#203a43,#2c5364,#1c92d2);
    background-size: 400% 400%;
    animation: gradient 10s ease infinite;
}

@keyframes gradient{
    0%{background-position:0% 50%;}
    50%{background-position:100% 50%;}
    100%{background-position:0% 50%;}
}

.container{
    background: rgba(255,255,255,0.1);
    padding:30px;
    width:380px;
    border-radius:20px;
    backdrop-filter: blur(15px);
    box-shadow:0 0 25px rgba(0,0,0,0.5);
    color:white;
    text-align:center;
}

h1{
    margin-bottom:15px;
}

input{
    width:100%;
    padding:12px;
    border:none;
    outline:none;
    border-radius:10px;
    margin-top:10px;
    font-size:16px;
}

.strength{
    margin-top:15px;
    font-weight:bold;
}

.progress{
    height:8px;
    border-radius:10px;
    margin-top:10px;
    background:#ccc;
    overflow:hidden;
}

.progress-bar{
    height:100%;
    width:0%;
    transition:0.4s;
}

.info{
    margin-top:20px;
    font-size:14px;
    text-align:left;
}

.info h3{
    margin-bottom:5px;
}
</style>
</head>

<body>

<div class="container">
    <h1>🔐 Password Strength Checker</h1>
    
    <input type="password" id="password" placeholder="Enter your password">
    
    <div class="strength" id="strengthText"></div>
    
    <div class="progress">
        <div class="progress-bar" id="progressBar"></div>
    </div>

    <div class="info">
        <h3>🛡 Cyber Security Tips:</h3>
        <ul>
            <li>Use at least 8-12 characters</li>
            <li>Include uppercase & lowercase letters</li>
            <li>Add numbers & special symbols</li>
            <li>Never share OTP or passwords</li>
            <li>Enable Two-Factor Authentication</li>
        </ul>
    </div>
</div>

<script>
let password = document.getElementById("password");
let strengthText = document.getElementById("strengthText");
let progressBar = document.getElementById("progressBar");

password.addEventListener("input", function(){
    let value = password.value;
    let strength = 0;

    if(value.length >= 8) strength++;
    if(/[A-Z]/.test(value)) strength++;
    if(/[0-9]/.test(value)) strength++;
    if(/[@$!%*?&]/.test(value)) strength++;

    if(strength == 0){
        strengthText.innerHTML = "";
        progressBar.style.width = "0%";
    }
    else if(strength == 1){
        strengthText.innerHTML = "Weak Password";
        progressBar.style.width = "25%";
        progressBar.style.background = "red";
    }
    else if(strength == 2){
        strengthText.innerHTML = "Medium Password";
        progressBar.style.width = "50%";
        progressBar.style.background = "orange";
    }
    else if(strength == 3){
        strengthText.innerHTML = "Strong Password";
        progressBar.style.width = "75%";
        progressBar.style.background = "yellowgreen";
    }
    else{
        strengthText.innerHTML = "Very Strong Password";
        progressBar.style.width = "100%";
        progressBar.style.background = "lime";
    }
});
</script>

</body>
</html>
