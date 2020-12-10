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
## Iterate through Subnet
Use with caution, subnets can get quite large, an IPv6 /64 subnet has 18,446,744,073,709,551,616 addresses.
```java
show("192.168.5.0/24");

static void show(String subnetStr) throws AddressStringException {
	iterateAll(new IPAddressString(subnetStr).toAddress(), 3);
}
	
static void iterateAll(IPAddress subnet, int edgeCount) {
	PrintStream out = System.out;
	BigInteger count = subnet.getCount();
	BigInteger bigEdge = BigInteger.valueOf(edgeCount), currCount = count;
	int i = 0;
	for(IPAddress addr: subnet.getIterable()) {
		currCount = currCount.subtract(BigInteger.ONE);
		if(i < edgeCount) { // initial values
			out.println(++i + ": " + addr);
		} else if(currCount.compareTo(bigEdge) < 0) { // end values
			out.println(count.subtract(currCount) + ": " + addr);
		} else if(i == edgeCount) {
			out.println("skipping...");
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
	PrintStream out = System.out;
	if(subnet.getCount().
			compareTo(BigInteger.valueOf(2 * (edgeCount + 1))) < 0) {
		// the subnet is small, just print it
		int i = 0;
		for(IPAddress addr: subnet.getIterable()) {
			out.println(++i + ": " + addr);
		}
	} else {
		// print low boundary addresses
		IPAddress lower = subnet.getLower();
		for(int increment = 0; increment < edgeCount; increment++) {
			out.println((increment + 1) + ": " + 
				lower.increment(increment));
		}
		System.out.println("skipping...");
		// print high boundary addresses
		IPAddress upper = subnet.getUpper();
		BigInteger count = subnet.getCount();
		for(int decrement = 1 - edgeCount; decrement <= 0; decrement++) {
	    		out.println(count.add(BigInteger.valueOf(decrement)) +
	    			": " + upper.increment(decrement));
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
    blocks are [209.152.214.112/30, 209.152.214.116/32, 209.152.214.118/31]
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
	iterator.forEachRemaining(subnetSet::add);

	PrintStream out = System.out;
	out.println("original block: " + subnet);
	out.println("prefix length increased by " + bitShift + ": " + newSubnets);
	out.println("subnets: " + subnetSet + "\n");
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
	PrintStream out = System.out;
	int subnetPrefixLength = subnet.getPrefixLength();
	out.println(subnet + " size " + subnet.getCount());
	String nextIndent = "";
	while(subnetPrefixLength + bitShift <= subnet.getBitCount()) {
		// adjust original subnet prefix length
		subnetPrefixLength += bitShift;
		IPAddress blocks = subnet.setPrefixLength(
			subnetPrefixLength, false);
			
		// iterate through all prefixes
		Iterator<? extends IPAddress> blocksIterator =
			blocks.prefixBlockIterator();
		while(true) {
			IPAddress next = blocksIterator.next();
			String node = next + " size " + next.getCount();
			out.print(nextIndent);
			if(blocksIterator.hasNext()) {
				out.print(LEFT_ELBOW);
				out.println(node);
			} else {
				out.print(RIGHT_ELBOW);
				out.println(node);
				break;
			}
		}
		nextIndent += BELOW_ELBOWS;
	}
}

static String LEFT_ELBOW = "\u251C\u2500", // |-
	BETWEEN_ELBOWS = "\u2502 ",        // |
	RIGHT_ELBOW = "\u2514\u2500",      // '-
	BELOW_ELBOWS = "  ";
```
Output:
```
192.168.0.0/29 size 8
├─192.168.0.0/30 size 4
└─192.168.0.4/30 size 4
  ├─192.168.0.0/31 size 2
  ├─192.168.0.2/31 size 2
  ├─192.168.0.4/31 size 2
  └─192.168.0.6/31 size 2
    ├─192.168.0.0/32 size 1
    ├─192.168.0.1/32 size 1
    ├─192.168.0.2/32 size 1
    ├─192.168.0.3/32 size 1
    ├─192.168.0.4/32 size 1
    ├─192.168.0.5/32 size 1
    ├─192.168.0.6/32 size 1
    └─192.168.0.7/32 size 1
```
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
	while(true) {
		IPAddress next = blocksIterator.next();
		if(blocksIterator.hasNext()) {
			recurseBlocks(next, secondIndent + LEFT_ELBOW,
				secondIndent + BETWEEN_ELBOWS, bitShift);
		} else {
			recurseBlocks(next, secondIndent + RIGHT_ELBOW,
				secondIndent + BELOW_ELBOWS, bitShift);
			if(prefLength >= subnet.getBitCount()) {
				System.out.println(secondIndent);
			}
			break;
		}
	}
}
```
Output:
```
192.168.0.0/29 size 8
├─192.168.0.0/30 size 4
│ ├─192.168.0.0/31 size 2
│ │ ├─192.168.0.0/32 size 1
│ │ └─192.168.0.1/32 size 1
│ │ 
│ └─192.168.0.2/31 size 2
│   ├─192.168.0.2/32 size 1
│   └─192.168.0.3/32 size 1
│   
└─192.168.0.4/30 size 4
  ├─192.168.0.4/31 size 2
  │ ├─192.168.0.4/32 size 1
  │ └─192.168.0.5/32 size 1
  │ 
  └─192.168.0.6/31 size 2
    ├─192.168.0.6/32 size 1
    └─192.168.0.7/32 size 1
```
&#8203;
## Derive New Subnet from Existing CIDR Subnet
The examples above iterate through prefixes, but if you want to derive a specific one:
```java
adjustSubnet("192.168.0.0/28", 2, "0.0.0.12");
adjustSubnet("2001:0db8:85a3::/64", 3, "0:0:0:0:e000::");

static void adjustSubnet(String original, int bitShift, String additionalPrefStr) {
	IPAddress subnet = new IPAddressString(original).getAddress();

	PrintStream out = System.out;
	out.println("original block: " + subnet + " with count " +
		subnet.getCount());
	
	IPAddress additionalPrefix = new IPAddressString(additionalPrefStr).
		getAddress();
	IPAddress newSubnet = subnet.adjustPrefixLength(bitShift);
	IPAddress specifiedSubnet = newSubnet.bitwiseOr(additionalPrefix, true);

	out.println("prefix length increased by " + bitShift + ": " +
		newSubnet + " with count " + newSubnet.getCount());
	out.println("after inserting additional prefix: " + specifiedSubnet +
		" with count " + specifiedSubnet.getCount());

	IPAddress originalSubnet = specifiedSubnet.adjustPrefixLength(-bitShift);

	out.println("back to original " + originalSubnet + " with count " +
		originalSubnet.getCount() + "\n");
}
```
Output:
```
original block: 192.168.0.0/28 with count 16
prefix length increased by 2: 192.168.0.0/30 with count 4
after inserting additional prefix: 192.168.0.12/30 with count 4
back to original 192.168.0.0/28 with count 16

original block: 2001:db8:85a3::/64 with count 18446744073709551616
prefix length increased by 3: 2001:db8:85a3::/67 with count 2305843009213693952
after inserting additional prefix: 2001:db8:85a3:0:e000::/67 with count 2305843009213693952
back to original 2001:db8:85a3::/64 with count 18446744073709551616
```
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
