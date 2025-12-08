# First_Repo
My First Repository
# Run: python3 calc_safe.py
import operator

ops = {
    '+': operator.add,
    '-': operator.sub,
    '*': operator.mul,
    '/': operator.truediv,
    '%': operator.mod,
    '^': operator.pow,   # use ^ to mean power here (not bitwise)
}

def calculate(a, op, b):
    if op not in ops:
        raise ValueError(f"Unsupported operator: {op}")
    if op == '/' and b == 0:
        raise ZeroDivisionError("Division by zero")
    return ops[op](a, b)

def main():
    print("Simple calculator — type 'quit' to exit")
    while True:
        s = input("Enter (a operator b) e.g. 3 * 4: ").strip()
        if s.lower() in ('quit', 'exit'):
            break
        parts = s.split()
        if len(parts) != 3:
            print("Format: number operator number (e.g. 2 + 2)")
            continue
        a_str, op, b_str = parts
        try:
            a = float(a_str)
            b = float(b_str)
            res = calculate(a, op, b)
        except Exception as e:
            print("Error:", e)
        else:
            # print integer-like numbers without .0
            if res == int(res):
                res = int(res)
            print("=", res)

if __name__ == "__main__":
    main()
