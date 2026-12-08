# EX-11 IMPLEMENTATION OF HUFFMAN CODING

## NAME : DHASHVANTH B
## Reg no : 212224230064

## Aim
To implement Huffman coding to compress the data using Python.

## Software Required
1. Anaconda - Python 3.7

## Algorithm:
### Step1:
<br> Get the input string from the user.


### Step2:
<br> Calculate the frequency of occurrence of each character in the input string.

### Step3:
<br> Create tree nodes for each character based on its frequency.

### Step4:
<br> Construct the Huffman tree by repeatedly combining the two nodes with the lowest frequencies.

### Step5:
<br> Generate and print the Huffman code for each character.

 
## Program:

``` Python
# Step 1: Get the input string
input_string = "dhashvanth b"  # Example input string
# Step 2: Calculate frequency of each character in the input string
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1
# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]
# Step 4: Main function to implement Huffman coding
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]
# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)
# Step 6: Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")

```

## Output:

<img width="517" height="247" alt="image" src="https://github.com/user-attachments/assets/a9459ad2-85b0-41ee-8418-1541537d36cf" />


## Result
Thus the huffman coding was implemented to compress the data using python programming.
