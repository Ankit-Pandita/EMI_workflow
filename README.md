from flask import Flask, request, jsonify
import random
import time

app = Flask(__name__)

payments = []

@app.route("/api/payment/initiate", methods=["POST"])
def payment():

    body = request.json

    txn_id = "TXN" + str(random.randint(1000, 9999))

    payment_data = {
        "transactionId": txn_id,
        "customerId": body.get("customerId"),
        "loanId": body.get("loanId"),
        "amount": body.get("amount"),
        "status": "PENDING"
    }

    payments.append(payment_data)

    return jsonify({
        "message": "payment request created",
        "data": payment_data
    })


@app.route("/api/payment/webhook", methods=["POST"])
def webhook():

    payload = request.json

    print("received webhook")
    print(payload)

    txn = payload.get("transactionId")
    status = payload.get("status")

    for p in payments:
        if p["transactionId"] == txn:
            p["status"] = status

    return jsonify({
        "success": True
    })


@app.route("/api/payment/failed", methods=["GET"])
def failed_payments():

    failed = []

    for p in payments:
        if p["status"] == "FAILED":
            failed.append(p)

    return jsonify(failed)


@app.route("/api/payment/retry/<txn_id>", methods=["POST"])
def retry_payment(txn_id):

    for p in payments:

        if p["transactionId"] == txn_id:

            retry = random.choice(["SUCCESS", "FAILED"])

            p["status"] = retry

            return jsonify({
                "transactionId": txn_id,
                "retryStatus": retry
            })

    return jsonify({
        "message": "transaction not found"
    }), 404


if __name__ == "__main__":
    app.run(port=5000, debug=True)
