const int discountThresholdKg = 10;
const int discountPercent = 10;

void printStallCard({
  required String owner,
  required String stall,
  required String town,
  String phone = 'Not available',
}) {
  print('====================================');
  print('STALL CARD');
  print('Owner : $owner');
  print('Stall : $stall');
  print('Town  : $town');
  print('Phone : $phone');
  print('====================================');
}

int calculateTotal(int kg, int pricePerKg) {
  return kg * pricePerKg;
}

int applyDiscount(int total, int kg) {
  if (kg >= discountThresholdKg) {
    int discountAmount = (total * discountPercent) ~/ 100;
    return total - discountAmount;
  }
  return total;
}

String marketAdvice(int total) {
  if (total >= 3000) {
    return 'Great day!';
  } else if (total >= 1500) {
    return 'Fair day.';
  } else {
    return 'Slow day. Try the evening crowd.';
  }
}

int calculateWeeksToSave(int targetAmount, int weeklySaving) {
  int saved = 0;
  int weeks = 0;

  while (saved < targetAmount) {
    saved += weeklySaving;
    weeks++;
  }

  return weeks;
}

void main() {
  String ownerName = 'Ekai';
  String stallName = 'Ekai Fresh Tilapia Stall';
  String marketTown = 'Kalokol';
  int pricePerKg = 250;

  // 1. The stall card
  printStallCard(
    owner: ownerName,
    stall: stallName,
    town: marketTown,
  );
  print('');

  // Quick customer answers (7 kg and 10 kg)
  int sevenKgTotal = calculateTotal(7, pricePerKg);
  int sevenKgFinal = applyDiscount(sevenKgTotal, 7);
  print('Customer check - 7 kg: KES $sevenKgFinal');

  int tenKgTotal = calculateTotal(10, pricePerKg);
  int tenKgFinal = applyDiscount(tenKgTotal, 10);
  print('Customer check - 10 kg: KES $tenKgFinal');
  print('');

  // 4. The price list (1 kg to 12 kg with discount applied)
  print('--- Price List (1 kg to 12 kg) ---');
  for (int kg = 1; kg <= 12; kg++) {
    int rawTotal = calculateTotal(kg, pricePerKg);
    int finalPrice = applyDiscount(rawTotal, kg);
    String note = kg >= discountThresholdKg ? ' (10% discount applied)' : '';
    print('$kg kg -> KES $finalPrice$note');
  }
  print('');

  // 5. Today's sales (14 kg)
  int soldTodayKg = 14;
  int todayRawTotal = calculateTotal(soldTodayKg, pricePerKg);
  int todayFinalTotal = applyDiscount(todayRawTotal, soldTodayKg);
  String advice = marketAdvice(todayFinalTotal);

  print('--- Today\'s Sales ---');
  print('Sold today: $soldTodayKg kg');
  print('Final total after discount: KES $todayFinalTotal');
  print('Market advice: $advice');
  print('');

  // 6. Saving for a solar panel
  int solarPanelCost = 12000;
  int weeklySavings = 1500;
  int weeksNeeded = calculateWeeksToSave(solarPanelCost, weeklySavings);

  print('--- Solar Panel Savings ---');
  print('Goal: KES $solarPanelCost at KES $weeklySavings/week');
  print('Weeks needed: $weeksNeeded weeks');
}
====================================
STALL CARD
Owner : Ekai
Stall : Ekai Fresh Tilapia Stall
Town  : Kalokol
Phone : Not available
====================================

Customer check - 7 kg: KES 1750
Customer check - 10 kg: KES 2250

--- Price List (1 kg to 12 kg) ---
1 kg -> KES 250
2 kg -> KES 500
3 kg -> KES 750
4 kg -> KES 1000
5 kg -> KES 1250
6 kg -> KES 1500
7 kg -> KES 1750
8 kg -> KES 2000
9 kg -> KES 2250
10 kg -> KES 2250 (10% discount applied)
11 kg -> KES 2475 (10% discount applied)
12 kg -> KES 2700 (10% discount applied)

--- Today's Sales ---
Sold today: 14 kg
Final total after discount: KES 3150
Market advice: Great day!

--- Solar Panel Savings ---
Goal: KES 12000 at KES 1500/week
Weeks needed: 8 weeks
# Week 1: The Market Stall Helper

## What the Program Does and How to Run It
`market_stall_helper.dart` helps Ekai calculate tilapia prices at Kalokol, apply bulk discounts, generate a 1 kg to 12 kg price list, evaluate daily sales, and estimate how many weeks it takes to save for a solar panel.

Run the program from your project directory with:

```bash
dart run market_stall_helper.dart
