<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Petra Wallet Testnet Faucet - Click & Mint</title>
<style>
  body { font-family: Arial, sans-serif; background: #f2f2f2; text-align: center; padding: 50px; }
  input, button { font-size: 16px; padding: 10px; margin: 10px; width: 400px; }
  button { background-color: #4CAF50; color: white; border: none; cursor: pointer; }
  button:hover { background-color: #45a049; }
  #result { margin-top: 20px; font-weight: bold; word-break: break-word; }
</style>
</head>
<body>
<h1>Petra Wallet Testnet Faucet</h1>
<p>Enter your wallet address and click "Mint Testnet Tokens"</p>

<input type="text" id="wallet" placeholder="0x..." />
<br>
<button onclick="mintTokens()">Mint Testnet Tokens</button>

<p id="result"></p>

<script>
async function mintTokens() {
    const wallet = document.getElementById("wallet").value.trim();
    if (!wallet.startsWith("0x") || wallet.length < 10) {
        document.getElementById("result").innerText = "⚠️ Please enter a valid wallet address!";
        return;
    }

    const url = "https://faucet.testnet.aptoslabs.com/mint?address=" + wallet;
    document.getElementById("result").innerText = "⏳ Sending request...";

    try {
        const response = await fetch(url, {
            method: "POST",
            headers: {
                "Content-Length": "0"
            }
        });
        const data = await response.json();

        if (data.amount) {
            document.getElementById("result").innerText = `✅ Success! ${data.amount} testnet tokens minted to ${wallet}`;
        } else {
            document.getElementById("result").innerText = `⚠️ Something went wrong: ${JSON.stringify(data)}`;
        }
    } catch (err) {
        document.getElementById("result").innerText = `❌ Error: ${err}`;
    }
}
</script>
</body>
</html>
