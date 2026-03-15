# pascal-s-triangle
numRows = int(input("Enter the number of rows: "))
res = []
for i in range(numRows):
    row = [1]
    for k in range(1, i + 1):
        value = row[-1] * (i - k + 1) // k
        row.append(value)
    res.append(row)
for row in res:
    print(row)
