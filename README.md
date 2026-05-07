from flask import Flask, request, jsonify
import uuid
from datetime import datetime

app = Flask(__name__)

# In-memory transaction store
transactions = {}

@app.route('/api/payment/initiate', methods=['POST'])
def initiate_payment():
    data = request.json

    transaction_id = str(uuid.uuid4())

    transaction = {
        "transactionId": transaction_id,
        "customerId": data.get("customerId"),
        "loanId": data.get("loanId"),
        "amount": data.get("amount"),
        "paymentMethod": data.get("paymentMethod"),
        "status": "PENDING",
        "createdAt": datetime.utcnow().isoformat()
    }

    transactions[transaction_id] = transaction

    return jsonify({
        "message": "Payment initiated successfully",
        "transaction": transaction
    }), 201


@app.route('/api/payment/webhook', methods=['POST'])
def payment_webhook():
    payload = request.json

    transaction_id = payload.get("transactionId")
    payment_status = payload.get("status")

    if transaction_id not in transactions:
        return jsonify({
            "error": "Transaction not found"
        }), 404

    transactions[transaction_id]["status"] = payment_status
    transactions[transaction_id]["updatedAt"] = datetime.utcnow().isoformat()

    return jsonify({
        "message": "Webhook processed successfully",
        "transaction": transactions[transaction_id]
    }), 200


@app.route('/api/payment/status/<transaction_id>', methods=['GET'])
def payment_status(transaction_id):

    if transaction_id not in transactions:
        return jsonify({
            "error": "Transaction not found"
        }), 404

    return jsonify(transactions[transaction_id]), 200


@app.route('/api/payment/retry/<transaction_id>', methods=['POST'])
def retry_payment(transaction_id):

    if transaction_id not in transactions:
        return jsonify({
            "error": "Transaction not found"
        }), 404

    transaction = transactions[transaction_id]

    if transaction["status"] == "SUCCESS":
        return jsonify({
            "message": "Payment already successful"
        }), 400

    transaction["status"] = "RETRY_INITIATED"
    transaction["retryAt"] = datetime.utcnow().isoformat()

    return jsonify({
        "message": "Retry initiated successfully",
        "transaction": transaction
    }), 200


@app.route('/api/health', methods=['GET'])
def health_check():
    return jsonify({
        "status": "UP",
        "service": "Payment EMI Workflow Service"
    })


if __name__ == '__main__':
    app.run(debug=True)
