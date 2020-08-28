* [Check if Subnet Contains Address or Subnet](#check-if-subnet-contains-address-or-subnet)
* [Check if Address or Subnet Falls within Arbitrary Address Range](#check-if-address-or-subnet-falls-within-arbitrary-address-range)
* [Select CIDR Prefix Block Subnets Containing an Address](#select-cidr-prefix-block-subnets-containing-an-address)
* [Select Addresses Contained by a CIDR Prefix Block Subnet](#select-addresses-contained-by-a-cidr-prefix-block-subnet)
* [Get Prefix Blocks Common to List of Addresses](#get-prefix-blocks-common-to-list-of-addresses)
* [Longest Prefix Match](#longest-prefix-match)
* [Select Addresses and Subnets within Arbitrary Address Range](#select-addresses-and-subnets-within-arbitrary-address-range)
* [Iterate through Subnet](#iterate-through-subnet)  
* [Iterate through Subnet Boundaries](#iterate-through-subnet-boundaries)
* [Sequential or Parallel Operations on Subnets using Streams](#sequential-or-parallel-operations-on-subnets-using-streams)
* [From Start and End Address, Get a Minimal List of CIDR Blocks Spanning the Range](#from-start-and-end-address-get-a-minimal-list-of-cidr-blocks-spanning-the-range)
* [From Start and End Address, Get a Single CIDR Block Covering Both](#from-start-and-end-address-get-a-single-cidr-block-covering-both)
* [Merge a List of Addresses or Subnets into a Minimal List of CIDR Blocks](#merge-a-list-of-addresses-or-subnets-into-a-minimal-list-of-cidr-blocks)
* [Break a CIDR Prefix Block into Direct Component Blocks](#break-a-cidr-prefix-block-into-direct-component-blocks)
* [Iteratively Break a CIDR Prefix Block into Component Blocks](#iteratively-break-a-cidr-prefix-block-into-component-blocks)
* [Derive New Subnet from Existing CIDR Subnet](#derive-new-subnet-from-existing-cidr-subnet)
* [Remove Address or Subnet from Subnet](#remove-address-or-subnet-from-subnet)


&#8203;
## Check if Subnet contains Address or Subnet
Containment and equality checks work the same regardless of whether something is a subnet or address.  In this example, the [network strings are parsed as networks because they have zero hosts](https://github.com/seancfoley/IPAddress/wiki/Code-Examples-1:-Creating,-Parsing,-Checking-Host-Address-Subnet,-Extracting-Address-Subnet-Info#parse-prefixed-ip-address-string-as-subnet-or-ip-address), so IPAddressString can be used to check for containment, avoiding IPAddress object creation.
```java
contains("10.10.20.0/30", "10.10.20.3");
contains("10.10.20.0/30", "10.10.20.5");
contains("10.10.20.0/30", "10.10.20.0/31");
contains("1::/64", "1::1");
contains("1::/64", "2::1");
contains("1::/64", "1::/32");
contains("1::/64", "1::/112");
contains("1::3-4:5-6", "1::4:5");   	
contains("1-2::/64", "2::");
contains("bla", "foo");

static void contains(String network, String address) {
	IPAddressString one = new IPAddressString(network);
	IPAddressString two = new IPAddressString(address);
	System.out.println(one +  " contains " + two + " " + one.contains(two));
}
```
Output:

    10.10.20.0/30 contains 10.10.20.3 true
    10.10.20.0/30 contains 10.10.20.5 false
    10.10.20.0/30 contains 10.10.20.0/31 true
    1::/64 contains 1::1 true
    1::/64 contains 2::1 false
    1::/64 contains 1::/32 false
    1::/64 contains 1::/112 true
    1::3-4:5-6 contains 1::4:5 true
    1-2::/64 contains 2:: true
    bla contains foo false

In the above example, the [network strings are parsed as networks because they have zero hosts](https://github.com/seancfoley/IPAddress/wiki/Code-Examples-1:-Creating,-Parsing,-Checking-Host-Address-Subnet,-Extracting-Address-Subnet-Info#parse-prefixed-ip-address-string-as-subnet-or-ip-address), allowing you to use IPAddressString.  

In some cases you may have an address with non-zero host and you wish to check the associated network (the prefix block subnet of all addresses sharing the same prefix) for containment of another address.  You can get the address for the prefix block and check that for containment.  Get the IPAddress and use [toPrefixBlock() to convert to the prefix block subnet](https://github.com/seancfoley/IPAddress/wiki/Code-Examples-1:-Creating,-Parsing,-Checking-Host-Address-Subnet,-Extracting-Address-Subnet-Info#to-get-just-the-prefix-block-subnet).  Or you can compare the prefixes themselves using prefixContains or prefixEquals of IPAddressString.
```java
String prefixedAddrStr = "10.10.20.1/30", addrStr = "10.10.20.3";
contains(prefixedAddrStr, addrStr);
enclosingBlockContains(prefixedAddrStr, addrStr);
prefixContains(prefixedAddrStr, addrStr);
		
prefixedAddrStr = "1::f/64";
addrStr = "1::1";
contains(prefixedAddrStr, addrStr);
enclosingBlockContains(prefixedAddrStr, addrStr);
prefixContains(prefixedAddrStr, addrStr);

static void enclosingBlockContains(String network, String address) {
	IPAddressString one = new IPAddressString(network);
	IPAddress oneAddr = new IPAddressString(network).getAddress().
		toPrefixBlock();
	IPAddress twoAddr = new IPAddressString(address).getAddress();
	System.out.println(one + " block " + oneAddr + " contains " + 
		twoAddr + " " + oneAddr.contains(twoAddr));
}

static void prefixContains(String network, String address) {
	IPAddressString one = new IPAddressString(network);
	IPAddressString two = new IPAddressString(address);
	System.out.println(one + " prefix contains " + two + " " + 
		one.prefixContains(two));
}
```
Output:
```
10.10.20.1/30 contains 10.10.20.3 false
10.10.20.1/30 block 10.10.20.0/30 contains 10.10.20.3 true
10.10.20.1/30 prefix contains 10.10.20.3 true
1::f/64 contains 1::1 false
1::f/64 block 1::/64 contains 1::1 true
1::f/64 prefix contains 1::1 true
```

&#8203;
## Check if Address or Subnet Falls within Arbitrary Address Range
```java
static void range(String lowerStr, String upperStr, String str)
		throws AddressStringException  {
	IPAddress lower = new IPAddressString(lowerStr).toAddress();
	IPAddress upper = new IPAddressString(upperStr).toAddress();
	IPAddress addr = new IPAddressString(str).toAddress();
	IPAddressSeqRange range = lower.toSequentialRange(upper);
	System.out.println(range + " contains " + addr + " " + 
		range.contains(addr));
}

range("192.200.0.0", "192.255.0.0", "192.200.3.0");
range("2001:0db8:85a3::8a2e:0370:7334", "2001:0db8:85a3::8a00:ff:ffff",
	"2001:0db8:85a3::8a03:a:b");
range("192.200.0.0", "192.255.0.0", "191.200.3.0");
range("2001:0db8:85a3::8a2e:0370:7334", "2001:0db8:85a3::8a00:ff:ffff",
	"2002:0db8:85a3::8a03:a:b");
```
Output:

    192.200.0.0 -> 192.255.0.0 contains 192.200.3.0 true
    2001:db8:85a3::8a00:ff:ffff -> 2001:db8:85a3::8a2e:370:7334 contains 2001:db8:85a3::8a03:a:b true
    192.200.0.0 -> 192.255.0.0 contains 191.200.3.0 false
    2001:db8:85a3::8a00:ff:ffff -> 2001:db8:85a3::8a2e:370:7334 contains 2002:db8:85a3::8a03:a:b false

&#8203;
## Select CIDR Prefix Block Subnets Containing an Address
Suppose we had some CIDR prefix blocks, and we wanted to know which ones contained a specific address.  

Starting with an array of address strings, we convert to a list of address objects.
```java
String addrStrs[] = {
	"62.109.3.240", "91.87.64.89", "209.97.191.87", "195.231.4.132",
	"212.253.90.111", "192.250.200.250", "26.154.36.255", "82.200.127.52",
	"103.192.63.244", "212.253.90.11", "109.197.13.33", "141.101.231.203",
	"212.74.202.30", "88.250.248.235", "188.18.253.203", "122.114.118.63",
	"186.169.171.32", "46.56.236.163", "195.231.4.217", "109.197.13.33",
	"109.197.13.149", "212.253.90.11", "194.59.250.237", "37.99.32.144",
	"185.148.82.122", "141.101.231.182", "37.99.32.76", "62.192.232.40",
	"62.109.11.226"};
List<IPv4Address> addresses = new ArrayList<>();
for(String str : addrStrs) {
	addresses.add(new IPAddressString(str).getAddress().toIPv4());
}
```
For this example, the CIDR prefix blocks will be /24 block of every address.  We construct a trie, adding those blocks to it:
```java
int prefixBlockLen = 24;
IPv4AddressTrie blocksTrie = new IPv4AddressTrie();
for(IPv4Address addr : addresses) {
	blocksTrie.add(addr.toPrefixBlock(prefixBlockLen));
}
System.out.println("From the list of " + addrStrs.length +
	" addresses,\nthere are " + blocksTrie.size() +  
	" unique address blocks of prefix length " +
	prefixBlockLen + ":\n" + blocksTrie);
```
Output:
```
From the list of 29 addresses,
there are 22 unique address blocks of prefix length 24:

○ 0.0.0.0/0 (22)
├─○ 0.0.0.0/1 (12)
│ ├─○ 0.0.0.0/2 (6)
│ │ ├─● 26.154.36.0/24 (1)
│ │ └─○ 32.0.0.0/3 (5)
│ │   ├─○ 32.0.0.0/4 (2)
│ │   │ ├─● 37.99.32.0/24 (1)
│ │   │ └─● 46.56.236.0/24 (1)
│ │   └─○ 62.0.0.0/8 (3)
│ │     ├─○ 62.109.0.0/20 (2)
│ │     │ ├─● 62.109.3.0/24 (1)
│ │     │ └─● 62.109.11.0/24 (1)
│ │     └─● 62.192.232.0/24 (1)
│ └─○ 64.0.0.0/2 (6)
│   ├─○ 80.0.0.0/4 (3)
│   │ ├─● 82.200.127.0/24 (1)
│   │ └─○ 88.0.0.0/6 (2)
│   │   ├─● 88.250.248.0/24 (1)
│   │   └─● 91.87.64.0/24 (1)
│   └─○ 96.0.0.0/3 (3)
│     ├─○ 96.0.0.0/4 (2)
│     │ ├─● 103.192.63.0/24 (1)
│     │ └─● 109.197.13.0/24 (1)
│     └─● 122.114.118.0/24 (1)
└─○ 128.0.0.0/1 (10)
  ├─○ 128.0.0.0/2 (4)
  │ ├─● 141.101.231.0/24 (1)
  │ └─○ 184.0.0.0/5 (3)
  │   ├─○ 184.0.0.0/6 (2)
  │   │ ├─● 185.148.82.0/24 (1)
  │   │ └─● 186.169.171.0/24 (1)
  │   └─● 188.18.253.0/24 (1)
  └─○ 192.0.0.0/3 (6)
    ├─○ 192.0.0.0/6 (3)
    │ ├─● 192.250.200.0/24 (1)
    │ └─○ 194.0.0.0/7 (2)
    │   ├─● 194.59.250.0/24 (1)
    │   └─● 195.231.4.0/24 (1)
    └─○ 208.0.0.0/5 (3)
      ├─● 209.97.191.0/24 (1)
      └─○ 212.0.0.0/8 (2)
        ├─● 212.74.202.0/24 (1)
        └─● 212.253.90.0/24 (1)
```
With a single operation we determine whether a block contains address 188.18.253.203:
```java
IPAddressString toFindAddrStr = new IPAddressString("188.18.253.203");
IPv4Address toFindBlockFor = toFindAddrStr.getAddress().toIPv4();
IPv4TrieNode containingNode = blocksTrie.elementsContaining(toFindBlockFor);
if(containingNode != null) {
	System.out.println("For address " + toFindBlockFor + 
		" containing block is " + containingNode.getKey() + "\n");
}
```
Output:
```
For address 188.18.253.203 containing block is 188.18.253.0/24
```

&#8203;
## Select Addresses Contained by a CIDR Prefix Block Subnet
Using the addresses from the previous example, we construct a trie from those addresses:
```java
IPv4AddressTrie addressTrie = new IPv4AddressTrie();
for(IPv4Address addr : addresses) {
	addressTrie.add(addr);
}
System.out.println("There are " + addressTrie.size() + 
	" unique addresses from the list of " + addrStrs.length + ":\n" + 
	addressTrie);
```
Output:
```
There are 27 unique addresses from the list of 29:

○ 0.0.0.0/0 (27)
├─○ 0.0.0.0/1 (14)
│ ├─○ 0.0.0.0/2 (7)
│ │ ├─● 26.154.36.255 (1)
│ │ └─○ 32.0.0.0/3 (6)
│ │   ├─○ 32.0.0.0/4 (3)
│ │   │ ├─○ 37.99.32.0/24 (2)
│ │   │ │ ├─● 37.99.32.76 (1)
│ │   │ │ └─● 37.99.32.144 (1)
│ │   │ └─● 46.56.236.163 (1)
│ │   └─○ 62.0.0.0/8 (3)
│ │     ├─○ 62.109.0.0/20 (2)
│ │     │ ├─● 62.109.3.240 (1)
│ │     │ └─● 62.109.11.226 (1)
│ │     └─● 62.192.232.40 (1)
│ └─○ 64.0.0.0/2 (7)
│   ├─○ 80.0.0.0/4 (3)
│   │ ├─● 82.200.127.52 (1)
│   │ └─○ 88.0.0.0/6 (2)
│   │   ├─● 88.250.248.235 (1)
│   │   └─● 91.87.64.89 (1)
│   └─○ 96.0.0.0/3 (4)
│     ├─○ 96.0.0.0/4 (3)
│     │ ├─● 103.192.63.244 (1)
│     │ └─○ 109.197.13.0/24 (2)
│     │   ├─● 109.197.13.33 (1)
│     │   └─● 109.197.13.149 (1)
│     └─● 122.114.118.63 (1)
└─○ 128.0.0.0/1 (13)
  ├─○ 128.0.0.0/2 (5)
  │ ├─○ 141.101.231.128/25 (2)
  │ │ ├─● 141.101.231.182 (1)
  │ │ └─● 141.101.231.203 (1)
  │ └─○ 184.0.0.0/5 (3)
  │   ├─○ 184.0.0.0/6 (2)
  │   │ ├─● 185.148.82.122 (1)
  │   │ └─● 186.169.171.32 (1)
  │   └─● 188.18.253.203 (1)
  └─○ 192.0.0.0/3 (8)
    ├─○ 192.0.0.0/6 (4)
    │ ├─● 192.250.200.250 (1)
    │ └─○ 194.0.0.0/7 (3)
    │   ├─● 194.59.250.237 (1)
    │   └─○ 195.231.4.128/25 (2)
    │     ├─● 195.231.4.132 (1)
    │     └─● 195.231.4.217 (1)
    └─○ 208.0.0.0/5 (4)
      ├─● 209.97.191.87 (1)
      └─○ 212.0.0.0/8 (3)
        ├─● 212.74.202.30 (1)
        └─○ 212.253.90.0/25 (2)
          ├─● 212.253.90.11 (1)
          └─● 212.253.90.111 (1)
```
With a single operation we determine what addresses are contained in 62.109.0.0/16:
```java
IPAddressString toFindAddrsInStr = new IPAddressString("62.109.0.0/16");
IPv4Address toFindAddrsIn = toFindAddrsInStr.getAddress().toIPv4();
IPv4TrieNode containedNode = addressTrie.elementsContainedBy(toFindAddrsIn);
if(containedNode != null) {
	System.out.println("For block " + toFindAddrsIn + 
		" contained addresses are:\n" + 
		containedNode.toTreeString(true, true));
}	
```
Output:
```
For block 62.109.0.0/16 contained addresses are:

○ 62.109.0.0/20 (2)
├─● 62.109.3.240 (1)
└─● 62.109.11.226 (1)
```
Trying the larger /8 block and printing the results in sorted order:
```java
IPv4Address largerBlock = toFindAddrsIn.adjustPrefixBySegment(false);
containedNode = addressTrie.elementsContainedBy(largerBlock);
if(containedNode != null) {
	System.out.println("For block " + largerBlock + " 
		contained addresses are:\n" + 
		containedNode.toTreeString(true, true));
	System.out.print("In order they are:");
	for(IPv4Address addr : containedNode) {
		System.out.print("\n" + addr);
	}
}
```
Output:
```
For block 62.0.0.0/8 contained addresses are:

○ 62.0.0.0/8 (3)
├─○ 62.109.0.0/20 (2)
│ ├─● 62.109.3.240 (1)
│ └─● 62.109.11.226 (1)
└─● 62.192.232.40 (1)

In order they are:
62.109.3.240
62.109.11.226
62.192.232.40
```

&#8203;
&#8203;
## Get Prefix Blocks Common to List of Addresses
This is precisely how the address trie works, it organizes by common prefix.
Using the address trie from the previous example, we iterate by block size to go from largest blocks (smallest prefix) to smallest blocks, and then skip the addresses.
```java
System.out.println(
	"\nThe common prefixes, in order from largest block size to smallest:");
Iterator<IPv4TrieNode> nodeIterator = addressTrie.blockSizeAllNodeIterator(true);
while(nodeIterator.hasNext()) {
	IPv4TrieNode next = nodeIterator.next();
	IPv4Address nextAddr = next.getKey();
	if(nextAddr.isPrefixed()) {
		System.out.println(nextAddr);
	} else {
		break;
	}
}
```
Output:
```
The common prefixes, in order from largest block size to smallest:
0.0.0.0/0
0.0.0.0/1
128.0.0.0/1
0.0.0.0/2
64.0.0.0/2
128.0.0.0/2
32.0.0.0/3
96.0.0.0/3
192.0.0.0/3
32.0.0.0/4
80.0.0.0/4
96.0.0.0/4
184.0.0.0/5
208.0.0.0/5
88.0.0.0/6
184.0.0.0/6
192.0.0.0/6
194.0.0.0/7
62.0.0.0/8
212.0.0.0/8
62.109.0.0/20
37.99.32.0/24
109.197.13.0/24
141.101.231.128/25
195.231.4.128/25
212.253.90.0/25
```

&#8203;
## Longest Prefix Match
We find the subnet with the longest matching prefix, which is the the smallest subnet containing an address (note that a new longest prefix match operation is coming in the next release which avoids the use of a linked list).  First we construct a trie from the list of subnets:
```java
static void add(IPv4AddressTrie trie, String addrStr) {
	trie.add(new IPAddressString(addrStr).getAddress().toIPv4());
}

IPv4AddressTrie trie = new IPv4AddressTrie();
trie.getRoot().setAdded(); // makes 0.0.0.0/0 an added node
add(trie, "127.0.0.1");
add(trie, "10.0.2.15");
add(trie, "8.9.8.12/31");
add(trie, "8.9.8.12/30");
add(trie, "8.9.8.9");
add(trie, "8.9.8.10");
add(trie, "8.9.8.8/29");
add(trie, "8.9.8.0/29");
add(trie, "8.9.8.0/24");
		
System.out.println(trie);
```
Here is the trie:
```
● 0.0.0.0/0 (10)
└─○ 0.0.0.0/1 (9)
  ├─○ 8.0.0.0/6 (8)
  │ ├─● 8.9.8.0/24 (7)
  │ │ └─○ 8.9.8.0/28 (6)
  │ │   ├─● 8.9.8.0/29 (1)
  │ │   └─● 8.9.8.8/29 (5)
  │ │     ├─○ 8.9.8.8/30 (2)
  │ │     │ ├─● 8.9.8.9 (1)
  │ │     │ └─● 8.9.8.10 (1)
  │ │     └─● 8.9.8.12/30 (2)
  │ │       └─● 8.9.8.12/31 (1)
  │ └─● 10.0.2.15 (1)
  └─● 127.0.0.1 (1)
```
We can use the elementsContaining method to get a list of all containing subnets (matching prefixes), and then we grab the last one in the list for the longest prefix match.
```java
longPrefMatch(trie, "8.9.8.10");
longPrefMatch(trie, "8.9.8.11");
longPrefMatch(trie, "8.9.8.12");
longPrefMatch(trie, "8.9.8.13");
longPrefMatch(trie, "8.9.8.14");

static void longPrefMatch(IPv4AddressTrie trie, String addrStr) {
	IPv4Address addr = new IPAddressString(addrStr).getAddress().toIPv4();
	IPv4TrieNode node = trie.elementsContaining(addr);
	IPv4Address result = lastInList(node);
	System.out.println("Longest prefix match for " + addr + " is " + result);
	IPv4AddressTrie listTrie = new IPv4AddressTrie();
	listTrie.addTrie(node);
	System.out.print("All matching prefixes: " + listTrie + "\n");
}
	
static IPv4Address lastInList(TrieNode<IPv4Address> node) {
	if (node == null) {
		return null;
	}
	TrieNode<IPv4Address> next;
	do {
		if((next = node.getLowerSubNode()) != null) {
			node = next;
		} else if((next = node.getUpperSubNode()) != null) {
			node = next;
		}
	} while(next != null);
	return node.getKey();
}

```
Output:
```
Longest prefix match for 8.9.8.10 is 8.9.8.10
All matching prefixes: 
● 0.0.0.0/0 (4)
└─● 8.9.8.0/24 (3)
  └─● 8.9.8.8/29 (2)
    └─● 8.9.8.10 (1)

Longest prefix match for 8.9.8.11 is 8.9.8.8/29
All matching prefixes: 
● 0.0.0.0/0 (3)
└─● 8.9.8.0/24 (2)
  └─● 8.9.8.8/29 (1)

Longest prefix match for 8.9.8.12 is 8.9.8.12/31
All matching prefixes: 
● 0.0.0.0/0 (5)
└─● 8.9.8.0/24 (4)
  └─● 8.9.8.8/29 (3)
    └─● 8.9.8.12/30 (2)
      └─● 8.9.8.12/31 (1)

Longest prefix match for 8.9.8.13 is 8.9.8.12/31
All matching prefixes: 
● 0.0.0.0/0 (5)
└─● 8.9.8.0/24 (4)
  └─● 8.9.8.8/29 (3)
    └─● 8.9.8.12/30 (2)
      └─● 8.9.8.12/31 (1)

Longest prefix match for 8.9.8.14 is 8.9.8.12/30
All matching prefixes: 
● 0.0.0.0/0 (4)
└─● 8.9.8.0/24 (3)
  └─● 8.9.8.8/29 (2)
    └─● 8.9.8.12/30 (1)
```

&#8203;
## Select Addresses and Subnets within Arbitrary Address Range
Starting with a list of address strings, we convert to addresses.  They will be the addresses used for the example.
```java
String ipv6AddrStrs [] = {
	"2001:4860:4860::8888", "2001:4860:4860::8844", "2620:fe::fe", 
	"2620:fe::9", "2620:119:35::35", "2620:119:53::53",
	"2606:4700:4700::1111", "2606:4700:4700::1001", "2a0d:2a00:1::2",
	"2a0d:2a00:2::2", "2620:74:1b::1:1", "2620:74:1c::2:2",
	"2001:4800:780e:510:a8cf:392e:ff04:8982",
	"2001:4801:7825:103:be76:4eff:fe10:2e49",
	"2a00:5a60::ad1:0ff", "2a00:5a60::ad2:0ff",
};
List<IPv6Address> addresses = new ArrayList<>();
for(String str : ipv6AddrStrs) {
	addresses.add(new IPAddressString(str).getAddress().toIPv6());
}
```
Create an address trie and add the addresses to it.
```java
IPv6AddressTrie addressTrie = new IPv6AddressTrie();
for(IPv6Address addr : addresses) {
	addressTrie.add(addr);
}
System.out.println("There are " + addressTrie.size() +
	" unique addresses in the trie:\n" + addressTrie);
		
```
Output:
```
There are 16 unique addresses in the trie:

○ ::/0 (16)
└─○ 2000::/4 (16)
  ├─○ 2000::/5 (12)
  │ ├─○ 2001:4800::/25 (4)
  │ │ ├─○ 2001:4800::/31 (2)
  │ │ │ ├─● 2001:4800:780e:510:a8cf:392e:ff04:8982 (1)
  │ │ │ └─● 2001:4801:7825:103:be76:4eff:fe10:2e49 (1)
  │ │ └─○ 2001:4860:4860::8800/120 (2)
  │ │   ├─● 2001:4860:4860::8844 (1)
  │ │   └─● 2001:4860:4860::8888 (1)
  │ └─○ 2600::/10 (8)
  │   ├─○ 2606:4700:4700::1000/119 (2)
  │   │ ├─● 2606:4700:4700::1001 (1)
  │   │ └─● 2606:4700:4700::1111 (1)
  │   └─○ 2620::/23 (6)
  │     ├─○ 2620::/24 (4)
  │     │ ├─○ 2620:74:18::/45 (2)
  │     │ │ ├─● 2620:74:1b::1:1 (1)
  │     │ │ └─● 2620:74:1c::2:2 (1)
  │     │ └─○ 2620:fe::/120 (2)
  │     │   ├─● 2620:fe::9 (1)
  │     │   └─● 2620:fe::fe (1)
  │     └─○ 2620:119::/41 (2)
  │       ├─● 2620:119:35::35 (1)
  │       └─● 2620:119:53::53 (1)
  └─○ 2a00::/12 (4)
    ├─○ 2a00:5a60::ad0:0/110 (2)
    │ ├─● 2a00:5a60::ad1:ff (1)
    │ └─● 2a00:5a60::ad2:ff (1)
    └─○ 2a0d:2a00::/46 (2)
      ├─● 2a0d:2a00:1::2 (1)
      └─● 2a0d:2a00:2::2 (1)
```
The arbitrary address range we choose for the example is 2610:: to 2a08::, so we will now show how to find the addresses within that range, using the trie.
We convert the trie to a sorted set so that we can obtain a subset using the range:
```java
AddressTrieSet<IPv6Address> set = addressTrie.asSet();
IPv6Address lowerBound = new IPAddressString("2610::").getAddress().toIPv6();
IPv6Address upperBound = new IPAddressString("2a08::").getAddress().toIPv6();
AddressTrieSet<IPv6Address> reducedSet = set.subSet(lowerBound, upperBound);
```
The subset has the addresses we are looking for.  It is backed by the original trie.  We can create a new trie so that we can alter it without affecting the original trie.
```java		
System.out.println("The reduced sorted set of size " + reducedSet.size() + 
	" has elements\n" + reducedSet);
		
AddressTrie<IPv6Address> reducedTrie = reducedSet.asTrie();
System.out.println("\nThe trimmed trie is:" + reducedTrie);
System.out.println("The compact trie view is:" + 
	reducedTrie.toAddedNodesTreeString());
```
Output:
```
The reduced sorted set of size 8 has elements
[2620:74:1b::1:1, 2620:74:1c::2:2, 2620:fe::9, 2620:fe::fe, 2620:119:35::35, 2620:119:53::53, 2a00:5a60::ad1:ff, 2a00:5a60::ad2:ff]

The trimmed trie is:
○ ::/0 (8)
└─○ 2000::/4 (8)
  ├─○ 2620::/23 (6)
  │ ├─○ 2620::/24 (4)
  │ │ ├─○ 2620:74:18::/45 (2)
  │ │ │ ├─● 2620:74:1b::1:1 (1)
  │ │ │ └─● 2620:74:1c::2:2 (1)
  │ │ └─○ 2620:fe::/120 (2)
  │ │   ├─● 2620:fe::9 (1)
  │ │   └─● 2620:fe::fe (1)
  │ └─○ 2620:119::/41 (2)
  │   ├─● 2620:119:35::35 (1)
  │   └─● 2620:119:53::53 (1)
  └─○ 2a00:5a60::ad0:0/110 (2)
    ├─● 2a00:5a60::ad1:ff (1)
    └─● 2a00:5a60::ad2:ff (1)

The compact trie view is 
○ ::/0
├─● 2620:74:1b::1:1
├─● 2620:74:1c::2:2
├─● 2620:fe::9
├─● 2620:fe::fe
├─● 2620:119:35::35
├─● 2620:119:53::53
├─● 2a00:5a60::ad1:ff
└─● 2a00:5a60::ad2:ff
```

&#8203;
## Iterate through Subnet
Use with caution, subnets can get quite large, an IPv6 /64 subnet has 18,446,744,073,709,551,616 addresses.
```java
show("192.168.5.0/24");

static void show(String subnetStr) throws AddressStringException {
	iterateAll(new IPAddressString(subnetStr).toAddress(), 3);
}
	
static void iterateAll(IPAddress subnet, int edgeCount) {
	BigInteger count = subnet.getCount();
	BigInteger bigEdge = BigInteger.valueOf(edgeCount), currCount = count;
	int i = 0;
	for(IPAddress addr: subnet.getIterable()) {
		currCount = currCount.subtract(BigInteger.ONE);
		if(i < edgeCount) { // initial values
			System.out.println(++i + ": " + addr);
		} else if(currCount.compareTo(bigEdge) < 0) { // end values
			System.out.println(count.subtract(currCount) + ": " +
				addr);
		} else if(i == edgeCount) {
			System.out.println("skipping...");
			i++;
		}
	}
}
```
Output:
```
1: 192.168.5.0/24
2: 192.168.5.1/24
3: 192.168.5.2/24
skipping...
254: 192.168.5.253/24
255: 192.168.5.254/24
256: 192.168.5.255/24
```

&#8203;
## Iterate through Subnet Boundaries
List addresses at the beginning and end of a subnet's address range.  Unlike the previous example, no caution is required with large subnets.
```java
show("2001:db8:abcd:0012::/64");

static void show(String subnetStr) throws AddressStringException {
	iterateEdges(new IPAddressString(subnetStr).toAddress(), 3);
}
	
static void iterateEdges(IPAddress subnet, int edgeCount) {
	if(subnet.getCount().
			compareTo(BigInteger.valueOf(2 * (edgeCount + 1))) < 0) {
		// the subnet is small, just print it
		int i = 0;
		for(IPAddress addr: subnet.getIterable()) {
			System.out.println(++i + ": " + addr);
		}
	} else {
		// print low boundary addresses
		IPAddress lower = subnet.getLower();
		for(int increment = 0; increment < edgeCount; increment++) {
			System.out.println((increment + 1) + ": " +
				lower.increment(increment));
		}
		System.out.println("skipping...");
		// print high boundary addresses
		IPAddress upper = subnet.getUpper();
		BigInteger count = subnet.getCount();
		for(int decrement = 1 - edgeCount; decrement <= 0; decrement++) {
	    		System.out.println(
				count.add(BigInteger.valueOf(decrement))
	    				+ ": " + upper.increment(decrement));
	    	}
	}
}
```
Output:
```
1: 2001:db8:abcd:12::/64
2: 2001:db8:abcd:12::1/64
3: 2001:db8:abcd:12::2/64
skipping...
18446744073709551614: 2001:db8:abcd:12:ffff:ffff:ffff:fffd/64
18446744073709551615: 2001:db8:abcd:12:ffff:ffff:ffff:fffe/64
18446744073709551616: 2001:db8:abcd:12:ffff:ffff:ffff:ffff/64
```

&#8203;
## Sequential or Parallel Operations on Subnets using Streams
The output for the example shows the worker threads in use for parallel processing.
```java
boolean inParallel = true;
operate("1.2.3.8/29", inParallel);
operate("::/124", inParallel);

static void operate(String str, boolean inParallel) {
	forEach(str, inParallel, addr -> {
		System.out.println("Handling " + addr + " in thread " +
			Thread.currentThread());
	});
}
	
static void forEach(String str, boolean inParallel,
		Consumer<? super IPAddress> action) {
	IPAddress addr = new IPAddressString(str).getAddress();
	Stream<? extends IPAddress> stream = addr.stream();
	if(inParallel) {
		stream = stream.parallel();
	}
	stream.forEach(action);
}
```
Output:

    Handling 1.2.3.12/29 in thread Thread[ForkJoinPool.commonPool-worker-7,5,main]
    Handling 1.2.3.8/29 in thread Thread[ForkJoinPool.commonPool-worker-15,5,main]
    Handling 1.2.3.14/29 in thread Thread[ForkJoinPool.commonPool-worker-9,5,main]
    Handling 1.2.3.15/29 in thread Thread[ForkJoinPool.commonPool-worker-3,5,main]
    Handling 1.2.3.11/29 in thread Thread[ForkJoinPool.commonPool-worker-13,5,main]
    Handling 1.2.3.10/29 in thread Thread[ForkJoinPool.commonPool-worker-5,5,main]
    Handling 1.2.3.9/29 in thread Thread[ForkJoinPool.commonPool-worker-11,5,main]
    Handling 1.2.3.13/29 in thread Thread[main,5,main]
    Handling ::e/124 in thread Thread[ForkJoinPool.commonPool-worker-5,5,main]
    Handling ::d/124 in thread Thread[ForkJoinPool.commonPool-worker-15,5,main]
    Handling ::7/124 in thread Thread[ForkJoinPool.commonPool-worker-7,5,main]
    Handling ::b/124 in thread Thread[ForkJoinPool.commonPool-worker-3,5,main]
    Handling ::5/124 in thread Thread[ForkJoinPool.commonPool-worker-11,5,main]
    Handling ::4/124 in thread Thread[ForkJoinPool.commonPool-worker-3,5,main]
    Handling ::2/124 in thread Thread[ForkJoinPool.commonPool-worker-9,5,main]
    Handling ::a/124 in thread Thread[main,5,main]
    Handling ::3/124 in thread Thread[ForkJoinPool.commonPool-worker-3,5,main]
    Handling ::9/124 in thread Thread[ForkJoinPool.commonPool-worker-13,5,main]
    Handling ::1/124 in thread Thread[ForkJoinPool.commonPool-worker-11,5,main]
    Handling ::6/124 in thread Thread[ForkJoinPool.commonPool-worker-7,5,main]
    Handling ::f/124 in thread Thread[ForkJoinPool.commonPool-worker-5,5,main]
    Handling ::c/124 in thread Thread[ForkJoinPool.commonPool-worker-15,5,main]
    Handling ::/124 in thread Thread[ForkJoinPool.commonPool-worker-3,5,main]
    Handling ::8/124 in thread Thread[ForkJoinPool.commonPool-worker-9,5,main]


&#8203;
## From Start and End Address, Get a Minimal List of CIDR Blocks Spanning the Range
```java
toPrefixBlocks("2001:db8:abcd:0012:1::","2001:db8:abcd:0012:3::");
toPrefixBlocks("1.1.1.111", "1.1.1.120");
	
static void toPrefixBlocks(String str1, String str2) {
	IPAddressString string1 = new IPAddressString(str1),
		string2 = new IPAddressString(str2);
	IPAddress addr1 = string1.getAddress(),
		addr2 = string2.getAddress();
	IPAddressSeqRange range = addr1.toSequentialRange(addr2);
	IPAddress blocks[] = range.spanWithPrefixBlocks();
	System.out.println("Starting with range " + range + ",\n" + 
		"CIDR prefix blocks are " + Arrays.asList(blocks) + "\n");
}
```
Output:

    Starting with range 2001:db8:abcd:12:1:: -> 2001:db8:abcd:12:3::,
    CIDR prefix blocks are [2001:db8:abcd:12:1::/80, 2001:db8:abcd:12:2::/80, 2001:db8:abcd:12:3::/128]

    Starting with range 1.1.1.111 -> 1.1.1.120,
    CIDR prefix blocks are [1.1.1.111/32, 1.1.1.112/29, 1.1.1.120/32]


&#8203;
## From Start and End Address, Get a Single CIDR Block Covering Both
In the example above, the prefix blocks span the range exactly.  If you are looking for just a single prefix block including both addresses:
```java
toPrefixBlock("2001:db8:abcd:0012:1::","2001:db8:abcd:0012:3::");
toPrefixBlock("1.1.1.111", "1.1.1.120");

static void toPrefixBlock(String str1, String str2) {
	IPAddressString string1 = new IPAddressString(str1),
		string2 = new IPAddressString(str2);
	IPAddress addr1 = string1.getAddress(),
		addr2 = string2.getAddress();
	System.out.println("Starting with range " + addr1.toSequentialRange(addr2) +
		",\nCIDR prefix block is " + addr1.coverWithPrefixBlock(addr2) +
		"\n");
}
```
Output:

    Starting with range 2001:db8:abcd:12:1:: -> 2001:db8:abcd:12:3::,
    CIDR prefix block is 2001:db8:abcd:12::/78

    Starting with range 1.1.1.111 -> 1.1.1.120,
    CIDR prefix block is 1.1.1.96/27


&#8203;
## Merge a List of Addresses or Subnets into a Minimal List of CIDR Blocks
```java
print(merge("209.152.214.112/30", "209.152.214.116/31", "209.152.214.118/31"));
print(merge("209.152.214.112/30", "209.152.214.116/32", "209.152.214.118/31"));
print(merge("1:2:3:4:8000::/65", "1:2:3:4::/66", "1:2:3:4:4000::/66", 
	"1:2:3:5:4000::/66", "1:2:3:5::/66", "1:2:3:5:8000::/65"));
	
static void print(IPAddress addresses[]) {
	System.out.println("blocks are " + Arrays.asList(addresses));
}
	
static IPAddress[] merge(String ...strs) {
	IPAddress first = new IPAddressString(strs[0]).getAddress();
	IPAddress remaining[] = Arrays.stream(strs, 1, strs.length).
			map(str -> new IPAddressString(str).getAddress()).
			toArray(IPAddress[]::new);
	return first.mergeToPrefixBlocks(remaining);
}
```
Output:

    blocks are [209.152.214.112/29]
    blocks are [209.152.214.116/32, 209.152.214.118/31, 209.152.214.112/30]
    blocks are [1:2:3:4::/63]

&#8203;
## Break a CIDR Prefix Block into Direct Component Blocks

Starting with a prefix block subnet, you can increase the prefix length of the subnet, while not changing the address values themselves.  Then the set of addresses have multiple different prefixes.  Then you can iterate through those prefix blocks.

```java
adjustBlock("192.168.0.0/28", 2);
	
static void adjustBlock(String original, int bitShift) {
	IPAddress subnet = new IPAddressString(original).getAddress();
	IPAddress newSubnets = subnet.setPrefixLength(subnet.getPrefixLength() + 
		bitShift, false);
	TreeSet<IPAddress> subnetSet = new TreeSet<IPAddress>();
	Iterator<? extends IPAddress> iterator = newSubnets.prefixBlockIterator();
	while (iterator.hasNext()) {
		subnetSet.add(iterator.next());
	}
	System.out.println("original block: " + subnet);
	System.out.println("prefix length increased by " + bitShift + ": " + 
		newSubnets);
	System.out.println("subnets: " + subnetSet + "\n");
}
```
Output:

    original block: 192.168.0.0/28
    prefix length increased by 2: 192.168.0.0-12/30
    subnets: [192.168.0.0/30, 192.168.0.4/30, 192.168.0.8/30, 192.168.0.12/30]

&#8203;
## Iteratively Break a CIDR Prefix Block into Component Blocks

You can iterate through prefixes repeatedly, in different orders.

Iterate, ordered by block size (breadth-first traversal):
```java
IPAddress subnet = new IPAddressString("192.168.0.0/29").getAddress();
listByDecreasingSize(subnet, 1);

static void listByDecreasingSize(IPAddress subnet, int bitShift) {
	int subnetPrefixLength = subnet.getPrefixLength();
	System.out.println(subnet + " size " + subnet.getCount());
	String indent = "|-", secondIndent = "  ";
	while(subnetPrefixLength + bitShift <= subnet.getBitCount()) {
		// adjust original subnet prefix length
		subnetPrefixLength += bitShift;
		IPAddress blocks = 
			subnet.setPrefixLength(subnetPrefixLength, false);
		// iterate through all prefixes
		Iterator<? extends IPAddress> blocksIterator = 
			blocks.prefixBlockIterator();
		while(blocksIterator.hasNext()) {
			IPAddress next = blocksIterator.next();
			System.out.println(indent + next + " size " + 
				next.getCount());
		}
		indent = secondIndent + "|-";
		secondIndent += "  ";
	}
}
```
Output:

    192.168.0.0/29 size 8
    |-192.168.0.0/30 size 4
    |-192.168.0.4/30 size 4
      |-192.168.0.0/31 size 2
      |-192.168.0.2/31 size 2
      |-192.168.0.4/31 size 2
      |-192.168.0.6/31 size 2
        |-192.168.0.0/32 size 1
        |-192.168.0.1/32 size 1
        |-192.168.0.2/32 size 1
        |-192.168.0.3/32 size 1
        |-192.168.0.4/32 size 1
        |-192.168.0.5/32 size 1
        |-192.168.0.6/32 size 1
        |-192.168.0.7/32 size 1

Iterate, ordered by block containment (depth-first traversal):
```java
IPAddress subnet = new IPAddressString("192.168.0.0/29").getAddress();
listByContainment(subnet, 1);

static void listByContainment(IPAddress subnet, int bitShift) {
	recurseBlocks(subnet, "", "", bitShift);
}
	
static void recurseBlocks(IPAddress subnet, String indent, String secondIndent, 
		int bitShift) {
	System.out.println(indent + subnet + " size " + subnet.getCount());
	int prefLength = subnet.getPrefixLength();
	if(prefLength >= subnet.getBitCount()) {
		return;
	}
	prefLength += bitShift;
	// adjust the current block prefix length by the increment
	IPAddress blocks = subnet.setPrefixLength(prefLength, false);
	// iterate through those blocks
	Iterator<? extends IPAddress> blocksIterator = 
		blocks.prefixBlockIterator();
	indent = secondIndent + "|-";
	String secIndent = secondIndent + "| ";
	while(true) {
		IPAddress next = blocksIterator.next();
		if(blocksIterator.hasNext()) {
			recurseBlocks(next, indent, secIndent, bitShift);
		} else {
			recurseBlocks(next, indent, secondIndent + "  ",
				bitShift);
			if(prefLength >= subnet.getBitCount()) {
				System.out.println(secondIndent);
			}
			break;
		}
	}
}
```
Output:

    192.168.0.0/29 size 8
    |-192.168.0.0/30 size 4
    | |-192.168.0.0/31 size 2
    | | |-192.168.0.0/32 size 1
    | | |-192.168.0.1/32 size 1
    | | 
    | |-192.168.0.2/31 size 2
    |   |-192.168.0.2/32 size 1
    |   |-192.168.0.3/32 size 1
    |   
    |-192.168.0.4/30 size 4
      |-192.168.0.4/31 size 2
      | |-192.168.0.4/32 size 1
      | |-192.168.0.5/32 size 1
      | 
      |-192.168.0.6/31 size 2
        |-192.168.0.6/32 size 1
        |-192.168.0.7/32 size 1

&#8203;
## Derive New Subnet from Existing CIDR Subnet
The examples above iterate through prefixes, but if you want to derive a specific one:
```java
adjustSubnet("192.168.0.0/28", 2, "0.0.0.12");
adjustSubnet("2001:0db8:85a3::/64", 3, "0:0:0:0:e000::");

static void adjustSubnet(String original, int bitShift, String additionalPrefStr) {
	IPAddress subnet = new IPAddressString(original).getAddress();

	System.out.println("original block: " + subnet + " with count " +
		subnet.getCount());
	
	IPAddress additionalPrefix = new IPAddressString(additionalPrefStr).
		getAddress();
	IPAddress newSubnet = subnet.adjustPrefixLength(bitShift);
	IPAddress specifiedSubnet = newSubnet.bitwiseOr(additionalPrefix, true);

	System.out.println("prefix length increased by " + bitShift + ": " +
		newSubnet + " with count " + newSubnet.getCount());
	System.out.println("inserted additional prefix " + specifiedSubnet +
		" with count " + specifiedSubnet.getCount());

	IPAddress originalSubnet = specifiedSubnet.adjustPrefixLength(-bitShift);

	System.out.println("back to original " + originalSubnet + " with count " +
		originalSubnet.getCount() + "\n");
}
```
Output:

    original block: 192.168.0.0/28 with count 16
    prefix length increased by 2: 192.168.0.0/30 with count 4
    inserted additional prefix 192.168.0.12/30 with count 4
    back to original 192.168.0.0/28 with count 16

    original block: 2001:db8:85a3::/64 with count 18446744073709551616
    prefix length increased by 3: 2001:db8:85a3::/67 with count 2305843009213693952
    inserted additional prefix 2001:db8:85a3:0:e000::/67 with count 2305843009213693952
    back to original 2001:db8:85a3::/64 with count 18446744073709551616

&#8203;
## Remove Address or Subnet from Subnet
```java
String subnet = "192.0.10.0/28";
exclude(subnet, "192.0.10.1");
exclude(subnet, "192.0.10.2/31");

static void exclude(String addrStr, String sub) {
	IPAddress one = new IPAddressString(addrStr).getAddress();
	IPAddress two = new IPAddressString(sub).getAddress();
	IPAddress result[] = one.subtract(two);
	System.out.println("Removing " + two + " from " + one + " results in: " + 
		Arrays.asList(result));
	ArrayList<IPAddress> blockList = new ArrayList<>();
	for(IPAddress addr : result) {
		blockList.addAll(Arrays.asList(addr.spanWithPrefixBlocks()));
	}
	System.out.println("converted to prefix blocks: " + blockList + "\n");
}
```
Output:
```
Removing 192.0.10.1 from 192.0.10.0/28 results in: [192.0.10.0, 192.0.10.2-14/31]
converted to prefix blocks: [192.0.10.0/32, 192.0.10.2/31, 192.0.10.4/30, 192.0.10.8/29]

Removing 192.0.10.2/31 from 192.0.10.0/28 results in: [192.0.10.0/31, 192.0.10.4-12/30]
converted to prefix blocks: [192.0.10.0/31, 192.0.10.4/30, 192.0.10.8/29]
```
