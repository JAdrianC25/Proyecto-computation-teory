
# MiniLang Test Suite (12 Tests)

## Test 1
int x;
x = 5;
print(x);

## Test 2
int a;
int b;
a = 3;
b = 4;
print(a + b);

## Test 3
bool t;
t = true;
print(t);

## Test 4
int x;
x = 2 + 3 * 4;
print(x);

## Test 5
int x;
x = 3;
if (x < 5) {
  print(1);
} else {
  print(0);
}

## Test 6
int x;
x = 4;
if (x > 0) {
  if (x < 10) {
    print(1);
  }
}

## Test 7
int i;
i = 0;
while (i < 3) {
  print(i);
  i = i + 1;
}

## Test 8
int i;
int j;
i = 0;
while (i < 2) {
  j = 0;
  while (j < 2) {
    print(i + j);
    j = j + 1;
  }
  i = i + 1;
}

## Test 9
x = 5; // ERROR

## Test 10
int x;
bool b;
x = b; // ERROR

## Test 11
int i;
int s;
i = 1;
s = 0;
while (i <= 5) {
  s = s + i;
  i = i + 1;
}
print(s);

## Test 12
int n;
int f;
n = 5;
f = 1;
while (n > 1) {
  f = f * n;
  n = n - 1;
}
print(f);
