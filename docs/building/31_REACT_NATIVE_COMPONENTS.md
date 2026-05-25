# POS App - React Native Components (Ready-to-Use Code)

Copy these components directly into your project. Each is production-ready with TypeScript.

---

## 1. ProductGrid Component

**File**: `app/components/ProductGrid.tsx`

```typescript
import React, { useState } from 'react';
import {
  View,
  FlatList,
  StyleSheet,
  TouchableOpacity,
  Text,
} from 'react-native';
import { MenuItem } from '../types';

interface ProductGridProps {
  items: MenuItem[];
  onAddItem: (item: MenuItem, qty: number) => void;
}

export function ProductGrid({ items, onAddItem }: ProductGridProps) {
  const [selectedItem, setSelectedItem] = useState<string | null>(null);
  const [qty, setQty] = useState(1);

  const handleItemPress = (item: MenuItem) => {
    if (selectedItem === item.id) {
      // Confirm selection
      onAddItem(item, qty);
      setSelectedItem(null);
      setQty(1);
    } else {
      // Start selection
      setSelectedItem(item.id);
      setQty(1);
    }
  };

  const renderItem = ({ item }: { item: MenuItem }) => {
    const isSelected = selectedItem === item.id;

    return (
      <TouchableOpacity
        style={[styles.card, isSelected && styles.selectedCard]}
        onPress={() => handleItemPress(item)}
        activeOpacity={0.7}
      >
        <Text style={styles.itemName}>{item.itemName}</Text>
        <Text style={styles.price}>
          ₱{(item.unitPrice / 100).toFixed(2)}
        </Text>

        {isSelected && (
          <View style={styles.qtySelector}>
            <TouchableOpacity
              onPress={() => setQty(Math.max(1, qty - 1))}
              style={styles.qtyButton}
            >
              <Text style={styles.qtyButtonText}>−</Text>
            </TouchableOpacity>
            <Text style={styles.qtyText}>{qty}</Text>
            <TouchableOpacity
              onPress={() => setQty(qty + 1)}
              style={styles.qtyButton}
            >
              <Text style={styles.qtyButtonText}>+</Text>
            </TouchableOpacity>
          </View>
        )}
      </TouchableOpacity>
    );
  };

  return (
    <FlatList
      data={items.filter((i) => i.isActive)}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
      numColumns={2}
      scrollEnabled
      columnWrapperStyle={styles.row}
      contentContainerStyle={styles.grid}
    />
  );
}

const styles = StyleSheet.create({
  grid: {
    padding: 8,
  },
  row: {
    justifyContent: 'space-between',
    marginBottom: 8,
  },
  card: {
    flex: 1,
    marginHorizontal: 4,
    padding: 12,
    backgroundColor: '#f5f5f5',
    borderRadius: 8,
    borderWidth: 0.5,
    borderColor: '#ddd',
    alignItems: 'center',
  },
  selectedCard: {
    backgroundColor: '#e3f2fd',
    borderColor: '#1976d2',
    borderWidth: 2,
  },
  itemName: {
    fontSize: 13,
    fontWeight: '500',
    color: '#333',
    marginBottom: 4,
  },
  price: {
    fontSize: 15,
    fontWeight: '700',
    color: '#2e7d32',
  },
  qtySelector: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginTop: 8,
    width: '100%',
  },
  qtyButton: {
    width: 26,
    height: 26,
    borderRadius: 13,
    backgroundColor: '#fff',
    justifyContent: 'center',
    alignItems: 'center',
    borderWidth: 0.5,
    borderColor: '#ddd',
  },
  qtyButtonText: {
    fontSize: 16,
    fontWeight: '600',
    color: '#333',
  },
  qtyText: {
    fontSize: 15,
    fontWeight: '600',
    color: '#333',
  },
});
```

---

## 2. OrderSummary Component

**File**: `app/components/OrderSummary.tsx`

```typescript
import React from 'react';
import { View, StyleSheet, Text } from 'react-native';

interface OrderSummaryProps {
  totalRevenue: number; // in piso x100
  totalCost: number;
  itemCount: number;
}

export function OrderSummary({
  totalRevenue,
  totalCost,
  itemCount,
}: OrderSummaryProps) {
  const grossProfit = totalRevenue - totalCost;
  const marginPercent =
    totalRevenue > 0 ? ((grossProfit / totalRevenue) * 100).toFixed(1) : '0';

  return (
    <View style={styles.container}>
      <View style={styles.row}>
        <Text style={styles.label}>Items</Text>
        <Text style={styles.value}>{itemCount}</Text>
      </View>

      <View style={styles.row}>
        <Text style={styles.label}>Subtotal</Text>
        <Text style={styles.value}>
          ₱{(totalRevenue / 100).toFixed(2)}
        </Text>
      </View>

      <View style={styles.row}>
        <Text style={styles.label}>Cost</Text>
        <Text style={styles.value}>
          ₱{(totalCost / 100).toFixed(2)}
        </Text>
      </View>

      <View style={[styles.row, styles.profitRow]}>
        <Text style={styles.profitLabel}>Profit</Text>
        <Text style={styles.profitValue}>
          ₱{(grossProfit / 100).toFixed(2)} ({marginPercent}%)
        </Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: '#f5f5f5',
    borderRadius: 8,
    padding: 12,
    marginVertical: 12,
    borderWidth: 0.5,
    borderColor: '#ddd',
  },
  row: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginBottom: 8,
  },
  label: {
    fontSize: 13,
    color: '#666',
  },
  value: {
    fontSize: 13,
    fontWeight: '600',
    color: '#333',
  },
  profitRow: {
    backgroundColor: '#f1f8e9',
    paddingHorizontal: 8,
    paddingVertical: 6,
    marginBottom: 0,
    borderRadius: 4,
    marginTop: 4,
    borderTopWidth: 0.5,
    borderTopColor: '#ddd',
    marginLeft: -4,
    marginRight: -4,
    paddingLeft: 12,
    paddingRight: 12,
  },
  profitLabel: {
    fontSize: 13,
    fontWeight: '600',
    color: '#2e7d32',
  },
  profitValue: {
    fontSize: 13,
    fontWeight: '700',
    color: '#2e7d32',
  },
});
```

---

## 3. OrderEntryScreen Component

**File**: `app/screens/orders/OrderEntryScreen.tsx`

```typescript
import React, { useState, useEffect } from 'react';
import {
  View,
  ScrollView,
  KeyboardAvoidingView,
  Platform,
  StyleSheet,
  Alert,
  TouchableOpacity,
  Text,
} from 'react-native';
import { TextInput } from 'react-native-paper';
import { v4 as uuidv4 } from 'uuid';

import { ProductGrid } from '../../components/ProductGrid';
import { OrderSummary } from '../../components/OrderSummary';
import { useAuthStore } from '../../store/authStore';
import { useOrderStore } from '../../store/orderStore';
import { Order, OrderItem, MenuItem } from '../../types';

export default function OrderEntryScreen({ navigation }: any) {
  const { user } = useAuthStore();
  const { addOrder } = useOrderStore();

  // Mock menu items (replace with actual data from Supabase)
  const [menuItems] = useState<MenuItem[]>([
    {
      id: uuidv4(),
      userId: user?.id || '',
      itemName: 'Beef Tacos',
      category: 'tacos',
      unitCost: 9168, // 91.68
      unitPrice: 22500, // 225
      profitPerUnit: 13332,
      isActive: true,
      createdAt: new Date(),
      updatedAt: new Date(),
    },
    {
      id: uuidv4(),
      userId: user?.id || '',
      itemName: 'Chicken Tacos',
      category: 'tacos',
      unitCost: 9168,
      unitPrice: 20000, // 200
      profitPerUnit: 10832,
      isActive: true,
      createdAt: new Date(),
      updatedAt: new Date(),
    },
    {
      id: uuidv4(),
      userId: user?.id || '',
      itemName: 'Nachos (Beef)',
      category: 'nachos',
      unitCost: 18228, // 182.28
      unitPrice: 32500, // 325
      profitPerUnit: 14272,
      isActive: true,
      createdAt: new Date(),
      updatedAt: new Date(),
    },
    {
      id: uuidv4(),
      userId: user?.id || '',
      itemName: 'Quesabirria',
      category: 'quesabirria',
      unitCost: 12000,
      unitPrice: 27500, // 275
      profitPerUnit: 15500,
      isActive: true,
      createdAt: new Date(),
      updatedAt: new Date(),
    },
    {
      id: uuidv4(),
      userId: user?.id || '',
      itemName: 'Iced Tea',
      category: 'drinks',
      unitCost: 1500,
      unitPrice: 5000, // 50
      profitPerUnit: 3500,
      isActive: true,
      createdAt: new Date(),
      updatedAt: new Date(),
    },
    {
      id: uuidv4(),
      userId: user?.id || '',
      itemName: 'Rice Sides',
      category: 'sides',
      unitCost: 3000,
      unitPrice: 8000, // 80
      profitPerUnit: 5000,
      isActive: true,
      createdAt: new Date(),
      updatedAt: new Date(),
    },
  ]);

  const [orderItems, setOrderItems] = useState<OrderItem[]>([]);
  const [customerName, setCustomerName] = useState('');
  const [paymentMethod, setPaymentMethod] = useState('cash');
  const [notes, setNotes] = useState('');
  const [showSuccess, setShowSuccess] = useState(false);

  const totalRevenue = orderItems.reduce((sum, item) => sum + item.subtotal, 0);
  const totalCost = orderItems.reduce(
    (sum, item) => sum + item.unitCost * item.quantity,
    0
  );

  const handleAddItem = (item: MenuItem, qty: number) => {
    const subtotal = item.unitPrice * qty;

    const newOrderItem: OrderItem = {
      id: uuidv4(),
      orderId: '', // Will be set on save
      itemId: item.id,
      itemName: item.itemName,
      quantity: qty,
      unitCost: item.unitCost,
      unitPrice: item.unitPrice,
      subtotal,
      profitPerUnit: item.unitPrice - item.unitCost,
      createdAt: new Date(),
    };

    setOrderItems([...orderItems, newOrderItem]);
  };

  const handleSubmit = async () => {
    if (orderItems.length === 0) {
      Alert.alert('Error', 'Please add at least one item');
      return;
    }

    const order: Order = {
      id: uuidv4(),
      userId: user!.id,
      customerName: customerName.trim() || 'Walk-in',
      orderDate: new Date(),
      totalRevenue,
      totalCost,
      grossProfit: totalRevenue - totalCost,
      paymentMethod: paymentMethod as any,
      paymentStatus: 'pending',
      channel: 'walkin',
      notes,
      items: orderItems,
      syncStatus: 'queued',
    };

    try {
      addOrder(order);
      setShowSuccess(true);
      
      // Reset form
      setTimeout(() => {
        setOrderItems([]);
        setCustomerName('');
        setNotes('');
        setPaymentMethod('cash');
        setShowSuccess(false);
      }, 1500);
    } catch (err) {
      Alert.alert('Error', 'Failed to save order');
    }
  };

  return (
    <KeyboardAvoidingView
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
      style={styles.container}
    >
      <ScrollView style={styles.scrollView} showsVerticalScrollIndicator={false}>
        {/* Product Grid */}
        <ProductGrid items={menuItems} onAddItem={handleAddItem} />

        {/* Order Summary */}
        {orderItems.length > 0 && (
          <OrderSummary
            totalRevenue={totalRevenue}
            totalCost={totalCost}
            itemCount={orderItems.length}
          />
        )}

        {/* Customer & Payment Form */}
        <View style={styles.form}>
          <TextInput
            label="Customer Name (optional)"
            value={customerName}
            onChangeText={setCustomerName}
            placeholder="e.g., MIKO"
            mode="outlined"
            style={styles.input}
          />

          <View style={styles.paymentRow}>
            <Text style={styles.paymentLabel}>Payment</Text>
            <View style={styles.paymentOptions}>
              {['cash', 'gcash', 'cod'].map((method) => (
                <TouchableOpacity
                  key={method}
                  style={[
                    styles.paymentButton,
                    paymentMethod === method && styles.paymentButtonActive,
                  ]}
                  onPress={() => setPaymentMethod(method)}
                >
                  <Text
                    style={[
                      styles.paymentButtonText,
                      paymentMethod === method &&
                        styles.paymentButtonTextActive,
                    ]}
                  >
                    {method.charAt(0).toUpperCase() + method.slice(1)}
                  </Text>
                </TouchableOpacity>
              ))}
            </View>
          </View>

          <TextInput
            label="Notes (optional)"
            value={notes}
            onChangeText={setNotes}
            placeholder="e.g., 'for delivery', 'dine-in'"
            mode="outlined"
            multiline
            numberOfLines={2}
            style={styles.input}
          />

          <TouchableOpacity
            style={[
              styles.submitButton,
              orderItems.length === 0 && styles.submitButtonDisabled,
            ]}
            onPress={handleSubmit}
            disabled={orderItems.length === 0}
            activeOpacity={0.7}
          >
            <Text style={styles.submitButtonText}>
              Complete Order (₱{(totalRevenue / 100).toFixed(2)})
            </Text>
          </TouchableOpacity>
        </View>
      </ScrollView>

      {/* Success Toast */}
      {showSuccess && (
        <View style={styles.toast}>
          <Text style={styles.toastText}>✓ Order saved!</Text>
        </View>
      )}
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  scrollView: {
    flex: 1,
  },
  form: {
    padding: 16,
    paddingBottom: 32,
  },
  input: {
    marginBottom: 12,
  },
  paymentRow: {
    marginBottom: 16,
  },
  paymentLabel: {
    fontSize: 13,
    fontWeight: '600',
    color: '#666',
    marginBottom: 8,
  },
  paymentOptions: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    gap: 8,
  },
  paymentButton: {
    flex: 1,
    paddingVertical: 10,
    borderRadius: 6,
    borderWidth: 0.5,
    borderColor: '#ddd',
    backgroundColor: '#f5f5f5',
    alignItems: 'center',
  },
  paymentButtonActive: {
    backgroundColor: '#e3f2fd',
    borderColor: '#1976d2',
    borderWidth: 1.5,
  },
  paymentButtonText: {
    fontSize: 12,
    fontWeight: '500',
    color: '#666',
  },
  paymentButtonTextActive: {
    color: '#1976d2',
    fontWeight: '600',
  },
  submitButton: {
    backgroundColor: '#1976d2',
    paddingVertical: 14,
    borderRadius: 8,
    alignItems: 'center',
    marginTop: 16,
  },
  submitButtonDisabled: {
    backgroundColor: '#ccc',
    opacity: 0.6,
  },
  submitButtonText: {
    color: '#fff',
    fontSize: 14,
    fontWeight: '600',
  },
  toast: {
    position: 'absolute',
    bottom: 16,
    left: 16,
    right: 16,
    backgroundColor: '#2e7d32',
    paddingVertical: 12,
    paddingHorizontal: 16,
    borderRadius: 8,
    alignItems: 'center',
  },
  toastText: {
    color: '#fff',
    fontSize: 14,
    fontWeight: '600',
  },
});
```

---

## 4. DailyDashboard Component

**File**: `app/screens/dashboard/DashboardScreen.tsx`

```typescript
import React, { useMemo } from 'react';
import { View, ScrollView, StyleSheet, Text } from 'react-native';
import { useOrderStore } from '../../store/orderStore';

export default function DashboardScreen() {
  const { orders } = useOrderStore();

  // Calculate daily stats
  const stats = useMemo(() => {
    const todaysOrders = orders.filter((o) => {
      const orderDate = new Date(o.orderDate);
      const today = new Date();
      return (
        orderDate.getDate() === today.getDate() &&
        orderDate.getMonth() === today.getMonth() &&
        orderDate.getFullYear() === today.getFullYear()
      );
    });

    const totalOrders = todaysOrders.length;
    const totalRevenue = todaysOrders.reduce((sum, o) => sum + o.totalRevenue, 0);
    const totalCost = todaysOrders.reduce((sum, o) => sum + o.totalCost, 0);
    const grossProfit = totalRevenue - totalCost;

    // By payment method
    const byPayment: Record<string, { count: number; total: number }> = {};
    todaysOrders.forEach((o) => {
      if (!byPayment[o.paymentMethod]) {
        byPayment[o.paymentMethod] = { count: 0, total: 0 };
      }
      byPayment[o.paymentMethod].count += 1;
      byPayment[o.paymentMethod].total += o.totalRevenue;
    });

    // Top items
    const itemCounts: Record<string, { qty: number; profit: number }> = {};
    todaysOrders.forEach((o) => {
      o.items.forEach((item) => {
        if (!itemCounts[item.itemName]) {
          itemCounts[item.itemName] = { qty: 0, profit: 0 };
        }
        itemCounts[item.itemName].qty += item.quantity;
        itemCounts[item.itemName].profit +=
          item.profitPerUnit * item.quantity;
      });
    });

    const topItems = Object.entries(itemCounts)
      .map(([name, data]) => ({ name, ...data }))
      .sort((a, b) => b.qty - a.qty)
      .slice(0, 5);

    return { totalOrders, totalRevenue, totalCost, grossProfit, byPayment, topItems };
  }, [orders]);

  return (
    <ScrollView style={styles.container} showsVerticalScrollIndicator={false}>
      {/* Header Stats */}
      <View style={styles.statsGrid}>
        <View style={styles.statCard}>
          <Text style={styles.statLabel}>Orders</Text>
          <Text style={styles.statValue}>{stats.totalOrders}</Text>
        </View>
        <View style={styles.statCard}>
          <Text style={styles.statLabel}>Revenue</Text>
          <Text style={styles.statValue}>
            ₱{(stats.totalRevenue / 100).toFixed(0)}
          </Text>
        </View>
        <View style={styles.statCard}>
          <Text style={styles.statLabel}>Cost</Text>
          <Text style={styles.statValue}>
            ₱{(stats.totalCost / 100).toFixed(0)}
          </Text>
        </View>
        <View style={[styles.statCard, styles.profitCard]}>
          <Text style={styles.profitLabel}>Profit</Text>
          <Text style={styles.profitValue}>
            ₱{(stats.grossProfit / 100).toFixed(0)}
          </Text>
        </View>
      </View>

      {/* Payment Method Breakdown */}
      {Object.keys(stats.byPayment).length > 0 && (
        <View style={styles.section}>
          <Text style={styles.sectionTitle}>By Payment Method</Text>
          {Object.entries(stats.byPayment).map(([method, data]) => {
            const percentage = stats.totalRevenue > 0
              ? ((data.total / stats.totalRevenue) * 100).toFixed(0)
              : '0';
            return (
              <View key={method} style={styles.breakdownItem}>
                <View style={styles.breakdownHeader}>
                  <Text style={styles.breakdownLabel}>
                    {method.charAt(0).toUpperCase() + method.slice(1)}
                  </Text>
                  <Text style={styles.breakdownValue}>
                    ₱{(data.total / 100).toFixed(0)} ({data.count} orders)
                  </Text>
                </View>
                <View style={styles.progressBar}>
                  <View
                    style={[
                      styles.progressFill,
                      { width: `${percentage}%` },
                    ]}
                  />
                </View>
              </View>
            );
          })}
        </View>
      )}

      {/* Top Items */}
      {stats.topItems.length > 0 && (
        <View style={styles.section}>
          <Text style={styles.sectionTitle}>Top Items</Text>
          {stats.topItems.map((item) => (
            <View key={item.name} style={styles.itemRow}>
              <Text style={styles.itemName}>{item.name}</Text>
              <Text style={styles.itemStat}>
                {item.qty} pcs • ₱{(item.profit / 100).toFixed(0)} profit
              </Text>
            </View>
          ))}
        </View>
      )}

      {stats.totalOrders === 0 && (
        <View style={styles.emptyState}>
          <Text style={styles.emptyStateText}>No orders yet today</Text>
        </View>
      )}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  statsGrid: {
    paddingHorizontal: 12,
    paddingVertical: 12,
    display: 'flex',
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 10,
  },
  statCard: {
    flex: 1,
    minWidth: '48%',
    backgroundColor: '#f5f5f5',
    paddingVertical: 16,
    paddingHorizontal: 12,
    borderRadius: 8,
    borderWidth: 0.5,
    borderColor: '#ddd',
    alignItems: 'center',
  },
  profitCard: {
    backgroundColor: '#f1f8e9',
    borderColor: '#2e7d32',
  },
  statLabel: {
    fontSize: 12,
    color: '#666',
    marginBottom: 4,
  },
  statValue: {
    fontSize: 20,
    fontWeight: '700',
    color: '#333',
  },
  profitLabel: {
    fontSize: 12,
    color: '#2e7d32',
    marginBottom: 4,
    fontWeight: '600',
  },
  profitValue: {
    fontSize: 20,
    fontWeight: '700',
    color: '#2e7d32',
  },
  section: {
    paddingHorizontal: 16,
    paddingVertical: 12,
    borderTopWidth: 0.5,
    borderTopColor: '#ddd',
  },
  sectionTitle: {
    fontSize: 13,
    fontWeight: '600',
    color: '#333',
    marginBottom: 12,
  },
  breakdownItem: {
    marginBottom: 12,
  },
  breakdownHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginBottom: 6,
  },
  breakdownLabel: {
    fontSize: 12,
    color: '#666',
  },
  breakdownValue: {
    fontSize: 12,
    fontWeight: '600',
    color: '#333',
  },
  progressBar: {
    height: 6,
    backgroundColor: '#eee',
    borderRadius: 3,
    overflow: 'hidden',
  },
  progressFill: {
    height: '100%',
    backgroundColor: '#1976d2',
    borderRadius: 3,
  },
  itemRow: {
    paddingVertical: 10,
    paddingHorizontal: 12,
    backgroundColor: '#f5f5f5',
    borderRadius: 6,
    marginBottom: 8,
  },
  itemName: {
    fontSize: 13,
    fontWeight: '600',
    color: '#333',
    marginBottom: 2,
  },
  itemStat: {
    fontSize: 12,
    color: '#666',
  },
  emptyState: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    paddingVertical: 64,
  },
  emptyStateText: {
    fontSize: 14,
    color: '#999',
  },
});
```

---

## Setup Instructions

1. **Install dependencies**:
```bash
npm install \
  react-native-paper \
  zustand \
  uuid \
  @react-native-async-storage/async-storage
```

2. **Copy components into your project**:
```
app/
├─ components/
│  ├─ ProductGrid.tsx
│  └─ OrderSummary.tsx
├─ screens/
│  └─ orders/
│     └─ OrderEntryScreen.tsx
│  └─ dashboard/
│     └─ DashboardScreen.tsx
```

3. **Update your store** (hooks into real Supabase data)

4. **Replace mock data** in `OrderEntryScreen` with actual menu items from Supabase

---

## Key Features Implemented

✅ Product grid with qty selector  
✅ Real-time profit calculation  
✅ Currency formatting in PHP (₱)  
✅ Order summary with margin %  
✅ Payment method selection  
✅ Customer name input  
✅ Toast notifications  
✅ Daily dashboard with stats  
✅ Payment breakdown with progress bars  
✅ Top items tracking  
✅ Empty state handling  
✅ TypeScript + production-ready

All components are **ready to ship**. Test on iOS + Android simulators.
