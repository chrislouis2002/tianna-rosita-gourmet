<template>
  <q-page class="checkout-page q-pa-md">
    <div class="checkout-container">

      <h2 class="checkout-title">Checkout</h2>

      <q-card class="checkout-card q-pa-md q-mb-md">
        <h3 class="text-h6 q-mb-sm">Order Type</h3>

        <q-option-group
          v-model="orderType"
          :options="orderTypeOptions"
          type="radio"
          color="red"
          inline
        />

        <div class="text-caption q-mt-sm">
          Choose whether you will eat at the café or receive your order by delivery.
        </div>
      </q-card>

      <q-card class="checkout-card q-pa-md q-mb-md">
        <h3 class="text-h6 q-mb-sm">Your Order</h3>

        <q-list bordered separator>
          <q-item
            v-for="(item, i) in store.cart"
            :key="item.id || i"
          >
            <q-item-section>
              <q-item-label>
                {{ item.name }}
                <span v-if="item.size">({{ item.size }})</span>
              </q-item-label>

              <q-item-label caption>
                Qty: {{ item.quantity }}
              </q-item-label>

              <div
                v-if="orderType === 'delivery' && item.requiresPackaging"
                class="packaging-selection q-mt-md"
              >
                <div class="text-weight-bold q-mb-sm">
                  Takeaway packaging
                </div>

                <div
                  v-for="portionIndex in item.quantity"
                  :key="portionIndex"
                  class="q-mb-sm"
                >
                  <q-select
                    v-model="item.packagingSelections[portionIndex - 1]"
                    :options="packagingOptions"
                    :label="`Portion ${portionIndex} packaging`"
                    outlined
                    dense
                    emit-value
                    map-options
                    clearable
                  />
                </div>
              </div>

              <q-item-label
                v-else-if="orderType === 'delivery' && !item.requiresPackaging"
                caption
              >
                No takeaway packaging required for this item.
              </q-item-label>
            </q-item-section>

            <q-item-section side>
              ₦{{ formatNaira(item.price * item.quantity) }}
            </q-item-section>
          </q-item>
        </q-list>

        <div class="checkout-total-breakdown">
          <div class="checkout-summary-row">
            <span>Food subtotal</span>
            <strong>₦{{ formatNaira(store.cartTotal) }}</strong>
          </div>

          <div class="checkout-summary-row">
            <span>Packaging fees</span>
            <strong>₦{{ formatNaira(packagingTotal) }}</strong>
          </div>

          <div class="checkout-summary-row checkout-grand-total">
            <span>Total to pay</span>
            <strong>₦{{ formatNaira(grandTotal) }}</strong>
          </div>

          <div
            v-if="orderType === 'delivery' && !packagingComplete"
            class="text-negative text-caption q-mt-sm"
          >
            Please select packaging for every portion that requires it.
          </div>
        </div>
      </q-card>

      <template v-if="!bankTransferStarted">

        <q-card class="checkout-card q-pa-md q-mb-md">
          <h3 class="text-h6 q-mb-sm">Your Details</h3>

          <q-input
            v-model="customer.name"
            label="Full Name"
            outlined
            dense
            class="q-mb-sm"
          />

          <q-input
            v-model="customer.email"
            label="Email"
            type="email"
            outlined
            dense
            class="q-mb-sm"
          />

          <q-input
            v-model="customer.phone"
            label="Phone Number"
            outlined
            dense
            class="q-mb-sm"
          />

          <q-input
            v-if="orderType === 'delivery'"
            v-model="customer.address"
            label="Delivery Address"
            type="textarea"
            outlined
            dense
            class="q-mt-sm"
            hint="Enter the full address where your order should be delivered."
          />
        </q-card>

        <q-card class="checkout-card payment-option q-mb-md">
          <q-card-section>
            <div class="payment-option-title">
              <span>💳</span>

              <div>
                <strong>Paystack</strong>

                <div class="payment-unavailable">
                  Temporarily Unavailable
                </div>
              </div>
            </div>

            <p class="payment-note">
              Online card payments are temporarily unavailable.
              Please use Bank Transfer for now.
            </p>
          </q-card-section>
        </q-card>

        <q-card class="checkout-card payment-option">
          <q-card-section>

            <div class="payment-option-title">
              <span>🏦</span>

              <div>
                <strong>Bank Transfer</strong>

                <div class="payment-available">
                  Available Now
                </div>
              </div>
            </div>

            <p class="payment-note">
              Transfer the exact amount shown in your order summary
              to our business account.
            </p>

            <q-btn
              label="Pay by Bank Transfer"
              color="red"
              class="full-width q-py-sm"
              :disable="!canStartTransfer"
              :loading="startingTransfer"
              @click="startBankTransfer"
            />

          </q-card-section>
        </q-card>

      </template>

      <q-card
        v-if="bankTransferStarted"
        class="checkout-card bank-transfer-card q-pa-md"
      >

        <div class="transfer-header">
          <h3>🏦 Bank Transfer</h3>

          <div class="timer">
            Time remaining:
            <strong>{{ formattedTime }}</strong>
          </div>
        </div>

        <q-separator class="q-my-md" />

        <div class="transfer-amount">
          <span>Amount to Transfer</span>

          <strong>
            ₦{{ formatNaira(grandTotal) }}
          </strong>
        </div>

        <div class="bank-details">

          <div class="bank-detail">
            <span>Bank Name</span>
            <strong>Moniepoint</strong>
          </div>

          <div class="bank-detail">
            <span>Account Name</span>
            <strong>Tiannas Treats Cafe</strong>
          </div>

          <div class="bank-detail account-number">
            <span>Account Number</span>
            <strong>7069637571</strong>
          </div>

        </div>

        <q-banner
          v-if="transferExpired"
          class="expired-banner q-mt-md"
        >
          Your bank transfer session has expired.
          Please refresh the page and start again.
        </q-banner>

        <template v-else>

          <p class="transfer-instructions">
            Please transfer the exact amount above to the account details
            provided. After completing your transfer, click the button below
            and send your payment receipt to us on WhatsApp.
          </p>

          <q-btn
            label="I've Made the Transfer — Send Receipt on WhatsApp"
            color="green"
            class="full-width q-py-sm"
            @click="sendReceiptToWhatsApp"
          />

        </template>

      </q-card>

    </div>
  </q-page>
</template>

<script>
import {
  defineComponent,
  reactive,
  ref,
  computed,
  onBeforeUnmount
} from "vue";

import { useMenu } from "stores/menus";
import { db } from "src/firebase";

import {
  collection,
  addDoc,
  serverTimestamp
} from "firebase/firestore";

export default defineComponent({
  name: "CheckoutPage",

  setup() {
    const store = useMenu();

    const customer = reactive({
      name: "",
      email: "",
      phone: "",
      address: ""
    });

    const orderType = ref("");

    const orderTypeOptions = [
      { label: "Eating In", value: "eating_in" },
      { label: "Delivery", value: "delivery" }
    ];

    const packagingOptions = [
      { label: "Small pack — ₦500", value: 500 },
      { label: "Large pack — ₦1,000", value: 1000 }
    ];

    // Ensure every packaging-required portion has its own selection slot.
    store.cart.forEach((item) => {
      if (item.requiresPackaging) {
        if (!Array.isArray(item.packagingSelections)) {
          item.packagingSelections = [];
        }

        while (item.packagingSelections.length < item.quantity) {
          item.packagingSelections.push(null);
        }

        if (item.packagingSelections.length > item.quantity) {
          item.packagingSelections.length = item.quantity;
        }
      }
    });

    const bankTransferStarted = ref(false);
    const startingTransfer = ref(false);
    const transferExpired = ref(false);

    const timeRemaining = ref(15 * 60);

    let timerInterval = null;

    const orderId = ref(null);
    const orderSnapshot = ref(null);

    const formatNaira = (amount) =>
      Number(amount || 0).toLocaleString("en-NG");

    const packagingTotal = computed(() => {
      if (orderType.value !== "delivery") {
        return 0;
      }

      return store.cart.reduce((total, item) => {
        if (!item.requiresPackaging) {
          return total;
        }

        const selections = Array.isArray(item.packagingSelections)
          ? item.packagingSelections
          : [];

        return total + selections
          .slice(0, item.quantity)
          .reduce((sum, price) => sum + (Number(price) || 0), 0);
      }, 0);
    });

    const grandTotal = computed(() =>
      Number(store.cartTotal || 0) + packagingTotal.value
    );

    const packagingComplete = computed(() => {
      if (orderType.value !== "delivery") {
        return true;
      }

      return store.cart.every((item) => {
        if (!item.requiresPackaging) {
          return true;
        }

        const selections = item.packagingSelections || [];

        return Array.from(
          { length: item.quantity },
          (_, index) => selections[index]
        ).every((price) => price === 500 || price === 1000);
      });
    });

    const canStartTransfer = computed(() => {
      return Boolean(
        orderType.value &&
        customer.name.trim() &&
        customer.email.trim() &&
        customer.phone.trim() &&
        (orderType.value !== "delivery" || customer.address.trim()) &&
        store.cart.length &&
        packagingComplete.value
      );
    });

    const formattedTime = computed(() => {
      const minutes = Math.floor(timeRemaining.value / 60);
      const seconds = timeRemaining.value % 60;

      return `${String(minutes).padStart(2, "0")}:${String(seconds).padStart(2, "0")}`;
    });

    const saveOrder = async (orderData) => {
      const orderRef = await addDoc(
        collection(db, "orders"),
        {
          ...orderData,
          createdAt: serverTimestamp()
        }
      );

      return orderRef.id;
    };

    const startCountdown = () => {
      clearInterval(timerInterval);

      timerInterval = setInterval(() => {
        if (timeRemaining.value <= 0) {
          clearInterval(timerInterval);
          transferExpired.value = true;
          return;
        }

        timeRemaining.value--;
      }, 1000);
    };

    const startBankTransfer = async () => {
      if (!canStartTransfer.value) {
        return;
      }

      startingTransfer.value = true;

      try {
        const items = store.cart.map((item) => {
          const selections = item.requiresPackaging &&
            orderType.value === "delivery"
            ? (item.packagingSelections || []).slice(0, item.quantity)
            : [];

          const itemPackagingFee = selections.reduce(
            (sum, price) => sum + (Number(price) || 0),
            0
          );

          return {
            ...item,
            packagingSelections: selections,
            packagingFee: itemPackagingFee
          };
        });

        const orderData = {
          customerName: customer.name.trim(),
          customerEmail: customer.email.trim(),
          customerPhone: customer.phone.trim(),

          orderType: orderType.value,
          deliveryAddress: orderType.value === "delivery"
            ? customer.address.trim()
            : "",

          items,

          foodSubtotal: Number(store.cartTotal),
          packagingTotal: Number(packagingTotal.value),
          total: Number(grandTotal.value),

          paymentMethod: "bank_transfer",
          status: "awaiting_payment_confirmation",
          transferSessionStartedAt: new Date().toISOString()
        };

        const newOrderId = await saveOrder(orderData);

        orderId.value = newOrderId;
        orderSnapshot.value = orderData;

        bankTransferStarted.value = true;
        transferExpired.value = false;
        timeRemaining.value = 15 * 60;

        startCountdown();

      } catch (error) {
        console.error(
          "Error starting bank transfer:",
          error
        );

        alert(
          "Something went wrong while creating your order. Please try again."
        );

      } finally {
        startingTransfer.value = false;
      }
    };

    const sendReceiptToWhatsApp = () => {
      if (transferExpired.value || !orderSnapshot.value) {
        return;
      }

      clearInterval(timerInterval);

      const savedOrder = orderSnapshot.value;

      const orderItems = savedOrder.items.map((item) => {
        let line = `• ${item.name}${item.size ? ` (${item.size})` : ""} × ${item.quantity}`;

        if (savedOrder.orderType === "delivery" && item.requiresPackaging) {
          const packagingLines = item.packagingSelections.map(
            (price, index) =>
              `   Portion ${index + 1}: ₦${formatNaira(price)} pack`
          );

          line += `\n${packagingLines.join("\n")}`;
          line += `\n   Packaging subtotal: ₦${formatNaira(item.packagingFee)}`;
        } else if (savedOrder.orderType === "eating_in") {
          line += "\n   Packaging: Not applicable";
        } else {
          line += "\n   Packaging: Not required";
        }

        return line;
      }).join("\n\n");

      const message =
`Hello Tiannas Treats Cafe,

I have completed my bank transfer.

Order ID: ${orderId.value}

Name: ${savedOrder.customerName}
Email: ${savedOrder.customerEmail}
Phone: ${savedOrder.customerPhone}

Order Type: ${savedOrder.orderType === "delivery" ? "Delivery" : "Eating In"}
${savedOrder.orderType === "delivery" ? `Delivery Address: ${savedOrder.deliveryAddress}` : ""}

Order:
${orderItems}

Food Subtotal: ₦${formatNaira(savedOrder.foodSubtotal)}
Packaging Total: ₦${formatNaira(savedOrder.packagingTotal)}
Final Amount Paid: ₦${formatNaira(savedOrder.total)}

I will attach my transfer receipt below.`;

      const whatsappNumber = "2348129691245";

      const whatsappUrl =
        `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;

      window.open(whatsappUrl, "_blank");
    };

    onBeforeUnmount(() => {
      clearInterval(timerInterval);
    });

    return {
      store,
      customer,
      orderType,
      orderTypeOptions,
      packagingOptions,
      packagingTotal,
      grandTotal,
      packagingComplete,
      canStartTransfer,
      formatNaira,
      bankTransferStarted,
      startingTransfer,
      transferExpired,
      formattedTime,
      startBankTransfer,
      sendReceiptToWhatsApp
    };
  }
});
</script>

<style scoped>
.checkout-page {
  min-height: 100vh;
  background: var(--trg-bg);
  color: var(--trg-text);
}


.checkout-container {
  width: min(720px, 100%);
  margin: 0 auto;
}


.checkout-title {
  font-family: "rubik", sans-serif;
  color: var(--trg-text);
}


.checkout-card {
  background: var(--trg-surface);
  color: var(--trg-text);
  border: 1px solid var(--trg-border);
  border-radius: 20px;
  box-shadow: var(--trg-shadow);
}


.checkout-card :deep(.q-list) {
  margin-top: 12px;
  overflow: hidden;
  border: 1px solid var(--trg-border) !important;
  border-radius: 14px;
  background: var(--trg-bg-elevated);
  color: var(--trg-text);
}


.checkout-card :deep(.q-item) {
  min-height: 72px;
  padding: 14px 16px;
  color: var(--trg-text);
  background: transparent;
}


.checkout-card :deep(.q-item + .q-item) {
  border-top: 1px solid var(--trg-divider);
}


.checkout-card :deep(.q-item__label) {
  color: var(--trg-text);
  font-size: 15px;
  font-weight: 600;
  line-height: 1.4;
}


.checkout-card :deep(.q-item__label--caption) {
  margin-top: 5px;
  color: var(--trg-text-secondary) !important;
  font-size: 13px;
  font-weight: 400;
  opacity: 1;
}


.checkout-card :deep(.q-item__section--side) {
  padding-left: 16px;
  color: var(--trg-text);
  font-size: 15px;
  font-weight: 600;
  white-space: nowrap;
}


.checkout-total {
  margin-top: 14px;
  padding: 16px 4px 2px;
  border-top: 1px solid var(--trg-divider);
  text-align: right;
  font-size: 22px;
  font-weight: 800;
  color: var(--trg-accent);
  letter-spacing: -0.3px;
}


.payment-option {
  overflow: hidden;
}


.payment-option-title {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 17px;
}


.payment-option-title > span {
  font-size: 28px;
}


.payment-unavailable {
  margin-top: 3px;
  font-size: 13px;
  color: #b3261e;
}


.payment-available {
  margin-top: 3px;
  font-size: 13px;
  color: #2e7d32;
}


.payment-note {
  margin: 16px 0;
  color: var(--trg-text-secondary);
  line-height: 1.6;
}


.bank-transfer-card {
  margin-top: 10px;
}


.transfer-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}


.transfer-header h3 {
  margin: 0;
}


.timer {
  color: var(--trg-text-secondary);
}


.timer strong {
  margin-left: 5px;
  color: var(--trg-accent);
}


.transfer-amount {
  padding: 18px;
  border-radius: 16px;
  background: var(--trg-surface-hover);
  color: var(--trg-text);
  border: 1px solid var(--trg-divider);
  text-align: center;
}


.transfer-amount span {
  display: block;
  font-size: 14px;
  color: var(--trg-text-secondary);
}


.transfer-amount strong {
  display: block;
  margin-top: 6px;
  font-size: 28px;
  color: var(--trg-accent);
}


.bank-details {
  margin-top: 20px;
}


.bank-detail {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  padding: 15px 0;
  border-bottom: 1px solid var(--trg-divider);
}


.bank-detail span {
  color: var(--trg-text-secondary);
}


.account-number strong {
  font-size: 18px;
  letter-spacing: 1px;
}


.transfer-instructions {
  margin: 22px 0;
  line-height: 1.7;
  color: var(--trg-text-secondary);
}


.expired-banner {
  background: var(--trg-accent-soft);
  color: #b3261e;
  border: 1px solid var(--trg-border);
  border-radius: 12px;
}


.checkout-page :deep(.q-field__control) {
  background: var(--trg-bg-elevated);
  color: var(--trg-text);
  border-radius: 10px;
}


.checkout-page :deep(.q-field--outlined .q-field__control:before) {
  border-color: var(--trg-border);
}


.checkout-page :deep(.q-field--outlined:hover .q-field__control:before) {
  border-color: var(--trg-accent);
}


.checkout-page :deep(.q-field--focused .q-field__control:after) {
  border-color: var(--trg-accent);
}


.checkout-page :deep(.q-field__native),
.checkout-page :deep(.q-field__input),
.checkout-page :deep(.q-field__label) {
  color: var(--trg-text);
}


.checkout-page :deep(.q-field__native::placeholder),
.checkout-page :deep(.q-field__input::placeholder) {
  color: var(--trg-text-secondary);
  opacity: 1;
}


.checkout-page :deep(.q-field__marginal),
.checkout-page :deep(.q-field__bottom) {
  color: var(--trg-text-secondary);
}


.full-width {
  width: 100%;
}


html[data-theme="dark"] .payment-unavailable,
html[data-theme="dark"] .expired-banner {
  color: #ffb4ab;
}


html[data-theme="dark"] .payment-available {
  color: #8ce99a;
}


@media screen and (max-width: 600px) {
  .checkout-page {
    padding: 16px 10px;
  }


  .transfer-header {
    align-items: flex-start;
    flex-direction: column;
  }


  .bank-detail {
    align-items: flex-start;
    flex-direction: column;
    gap: 5px;
  }
}
</style>
