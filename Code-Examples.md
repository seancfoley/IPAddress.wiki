Coming soon, examples showing how to use the address trie...

Creating, Parsing, Checking Host/Address/Subnet, Extracting Address/Subnet Info

* [Parse IP Address or Subnet String](#parse-ip-address-or-subnet-string)  
* [Parse and Check if String is an IP Address or Host Name](#parse-and-check-if-string-is-an-ip-address-or-host-name)   
* [Parse Socket Address](#parse-socket-address)
* [Convert to/from byte[], int, BigInteger or InetAddress](#convert-tofrom-bytes-int-biginteger-or-inetaddress)
* [Get Prefix Length, Network Mask, Network Address, Version, Subnet Size and Segments from CIDR Address or Subnet](#get-prefix-length-network-mask-network-address-version-subnet-size-and-segments-from-CIDR-address-or-subnet)
* [Parse Prefixed IP Address String as Subnet or IP Address](#parse-prefixed-as-subnet-or-ip-address)  
* [Check if Multicast](#check-if-multicast)

Subnetting and Other Subnet Operations

* [Check if Subnet Contains Address or Subnet](#check-if-subnet-contains-address-or-subnet)
* [Check if Address or Subnet Falls within Arbitrary Address Range](#check-if-address-or-subnet-falls-within-arbitrary-address-range)
* [Iterate through Subnet](#iterate-through-subnet)  
* [Iterate through Subnet Boundaries](#iterate-through-subnet-boundaries)
* [Sequential or Parallel Operations on Subnets using Streams](#sequential-or-parallel-operations-on-subnets-using-streams)
* [Convert Subnet Members to Integers using Filter, Map and Collect Stream Operations](#convert-subnet-members-to-Integers-using-filter-map-and-collect-stream-operations)
* [From Start and End Address, Get a Minimal List of CIDR Blocks Spanning the Range](#from-start-and-end-address-get-a-minimal-list-of-cidr-blocks-spanning-the-range)
* [From Start and End Address, Get a Single CIDR Block Covering Both](#from-start-and-end-address-get-a-single-cidr-block-covering-both)
* [Merge a List of Addresses or Subnets into a Minimal List of CIDR Blocks](#merge-a-list-of-addresses-or-subnets-into-a-minimal-list-of-cidr-blocks)
* [Break a CIDR Prefix Block into Direct Component Blocks](#break-a-cidr-prefix-block-into-direct-component-blocks)
* [Iteratively Break a CIDR Prefix Block into Component Blocks](#iteratively-break-a-cidr-prefix-block-into-component-blocks)
* [Derive New Subnet from Existing CIDR Subnet](#derive-new-subnet-from-existing-cidr-subnet)

Converting to/from Other Formats

* [Produce a Variety of Strings of an Address for Text Search](#produce-a-variety-of-strings-of-an-address-for-text-search)
* [Convert to Binary String](#convert-to-binary-string)  
* [Convert to/from IPv6 Address from/to MAC Address](#convert-tofrom-ipv6-address-fromto-mac-address)  
* [Convert to/from IPv6 Address from/to Ascii Base 85 Encoding](#convert-tofrom-ipv6-address-fromto-ascii-base-85-encoding)
* [Extend Address Classes for Customized Conversion to/from IPv4 Address from/to IPv6 Address](#extend-address-classes-for-customized-conversion-tofrom-ipv4-address-fromto-ipv6-address)
* [Write/Read Addresses to/from Direct Byte Buffer in Native Byte Order](#writeread-addresses-tofrom-direct-byte-buffer-in-native-byte-order)

## [Parse IP Address or Subnet String](https://stackoverflow.com/a/39355410/6801443)

Parses representations of IPv6 and IPv4 addresses and subnets.  For a list of supported formats, see [javadoc for IPAddressString](https://seancfoley.github.io/IPAddress/IPAddress/apidocs/inet/ipaddr/IPAddressString.html) or the [docs](https://seancfoley.github.io/IPAddress/#_Toc525135533) and [docs examples](https://seancfoley.github.io/IPAddress/#_Toc525135535)

### Java
You can either validate using exceptions:

```java
try {
	IPAddressString str = new IPAddressString("::1");
	IPAddress addr = str.toAddress();
	// use address
} catch(AddressStringException e) {
	// e.getMessage has validation error
}
```
... or avoid exceptions, instead checking for null:
```java
IPAddressString str = new IPAddressString("a:b:c:d:e-f:f:1.2-3.3.4/64");
IPAddress addr = str.getAddress();
if(addr != null) {
	// use address
}
```
### Kotlin
starting with address or subnet strings, using exceptions for invalid formats:
```kotlin
try {
	val ipv6AddressStr = IPAddressString("a:b:c:d::a:b/64")
	val ipv6Addr = ipv6AddressStr.toAddress()
	// use address
} catch(e: AddressStringException) {
	// e.message has validation error
}
```
starting with address or subnet strings, using nullable types and safe calls to handle invalid or unexpected formats:
```kotlin
val ipv6v4Str = "a:b:c:d:e:f:1.2.3.4/112"
val ipv6v4AddressStr = IPAddressString(ipv6v4Str)
val ipAddr: IPAddress? = ipv6v4AddressStr.address
```


## [Parse and Check if String is an IP Address or Host Name](https://stackoverflow.com/questions/9954140/check-if-a-string-is-a-hostname-or-an-ip-address-in-java/40121770#40121770)

Unlike java.net.InetAddress.getByName(), an invalid address or host will not trigger a DNS lookup.
```java
check("1.2.3.4");
check("1.2.a.4");
check("::1");
check("[::1]");
check("1.2.?.4"); 

static void check(String hostStr) {
	HostName host = new HostName(hostStr);
	try {
		host.validate();
		if(host.isAddress()) {
			System.out.println("address: " + host.asAddress());
		} else {
			System.out.println("host name: " + host);
		}
	} catch(HostNameException e) {
		System.out.println(e.getMessage());
	}
}
```
Output:

    address: 1.2.3.4
    host name: 1.2.a.4
    address: ::1
    address: ::1
    1.2.?.4 Host error: invalid character at index 4

## [Parse Socket Address](https://stackoverflow.com/questions/2345063/java-common-way-to-validate-and-convert-hostport-to-inetsocketaddress/54059023#54059023)
A socket address, or TCP address, consists of address and port, or possibly a host name and port.  Use HostName to parse.
```java
String hostName = "[a:b:c:d:e:f:a:b]:8080";
String hostName2 = "1.2.3.4:8080";
String hostName3 = "a.com:8080";
try {
	HostName host = new HostName(hostName);
	host.validate(); // to throw parse exception, rather than check for null
	InetSocketAddress address = host.asInetSocketAddress();
	HostName host2 = new HostName(hostName2);
	host2.validate();
	InetSocketAddress address2 = host2.asInetSocketAddress();
	HostName host3 = new HostName(hostName3);
	host3.validate();
	InetSocketAddress address3 = host3.asInetSocketAddress();
	// use socket addresses
} catch (HostNameException e) {
	String msg = e.getMessage();
	// handle improperly formatted host name or address string
}
```
## Convert to/from bytes, int, BigInteger or InetAddress

### IP-version polymorphic to byte[] and back:
```java
IPAddress loopback = new IPAddressString("::1").getAddress();
byte bytes[] = loopback.getBytes(); 
System.out.println(Arrays.toString(bytes));
IPAddress backAgain = new IPAddressGenerator().from(bytes);
System.out.println(backAgain);
```
Output:

    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1]
    ::1

### IP-version polymorphic to InetAddress and back:
```java
IPAddress loopback = new IPAddressString("::1").getAddress();
InetAddress inetAddress = loopback.toInetAddress();
System.out.println(inetAddress);
IPAddress andBackAgain = new IPAddressGenerator().from(inetAddress);
System.out.println(andBackAgain);
```
Output:

    /0:0:0:0:0:0:0:1
    ::1

### IP-version polymorphic to BigInteger and back:
```java
IPAddress loopback = new IPAddressString("::1").getAddress();
BigInteger value = loopback.getValue();
System.out.println(value);
byte bigIntBytes[] = value.toByteArray();
int byteCount = loopback.getByteCount();
if(bigIntBytes.length < byteCount) { // byte count determines version
	// add leading zeros to match version's expected byte count
	byte bytes[] = new byte[byteCount];
	System.arraycopy(bigIntBytes, 0, bytes, 
		bytes.length - bigIntBytes.length, bigIntBytes.length);
	bigIntBytes = bytes;
}
IPAddressGenerator generator = new IPAddressGenerator();
IPAddress andAgain = generator.from(bigIntBytes);
System.out.println(andAgain);
```
Output:

    1
    ::1

### IPv6 to BigInteger and back:
```java
IPv6Address loopbackv6 = new IPAddressString("::1").getAddress().toIPv6();
BigInteger bigVal = loopbackv6.getValue();
System.out.println(bigVal);
IPv6Address backAgainv6 = new IPv6Address(bigVal);
System.out.println(backAgainv6);
```
Output:

    1
    ::1

### IPv4 to int and back:
```java
IPv4Address loopbackv4 = new IPAddressString("127.0.0.1").
	getAddress().toIPv4();
int val = loopbackv4.intValue();
System.out.println(val);
IPv4Address backAgainv4 = new IPv4Address(val);
System.out.println(backAgainv4);
```
Output:

    2130706433
    127.0.0.1

## [Get Prefix Length, Network Mask, Network Address, Version, Subnet Size and Segments from CIDR Address or Subnet](https://stackoverflow.com/questions/2942299/converting-cidr-address-to-subnet-mask-and-network-address/40080039#40080039)
The code is entirely polymorphic.
```java
cidr("192.168.10.0/24");
cidr("2001:db8:abcd:0012::/64");

static void cidr(String str) {
	IPAddressString addrString = new IPAddressString(str);
	IPAddress addr = addrString.getAddress();
	IPVersion version = addrString.getIPVersion();
	IPAddressSegment[] segments = addr.getSegments();
	int bitLength = addr.getBitCount();
	BigInteger size = addr.getCount();
	Integer prefixLen = addr.getNetworkPrefixLength();
	IPAddress mask = addr.getNetworkMask();
	IPAddress maskNoPrefix = mask.removePrefixLength();

	// three different ways to get the network address
	IPAddress networkAddr = addr.mask(mask);
	IPAddress networkAddrAnotherWay = addr.getLower().withoutPrefixLength();
	IPAddress networkAddrOneMoreWay = addr.toZeroHost().withoutPrefixLength();
		
	System.out.println(version + " address: " + addr);
	System.out.println("prefix length: " + prefixLen);
	System.out.println("bit length: " + bitLength);
	System.out.println("segments: " + Arrays.asList(segments));
	System.out.println("size: " + size);
	System.out.println("mask with prefix: " + mask);
	System.out.println("mask: " + maskNoPrefix);
	System.out.println("network address: " + networkAddr + "\n");
}
```
Output:

    IPv4 address: 192.168.10.0/24
    prefix length: 24
    bit length: 32
    segments: [192, 168, 10, 0-255]
    size: 256
    mask with prefix: 255.255.255.0/24
    mask: 255.255.255.0
    network address: 192.168.10.0

    IPv6 address: 2001:db8:abcd:12::/64
    prefix length: 64
    bit length: 128
    segments: [0x2001, 0xdb8, 0xabcd, 0x12, 0x0-0xffff, 0x0-0xffff, 0x0-0xffff, 0x0-0xffff]
    size: 18446744073709551616
    mask with prefix: ffff:ffff:ffff:ffff::/64
    mask: ffff:ffff:ffff:ffff::
    network address: 2001:db8:abcd:12::

## [Parse Prefixed as Subnet or IP Address](https://github.com/seancfoley/IPAddress/issues/26)
By default, IP addresses with a host of zero (or IPAddress ranges whose boundaries have hosts of zero) are treated as subnets, while addresses with non-zero hosts are treated as single addresses.  For example:
```java
parse("1.2.0.0/16"); // this is a subnet of 65536 addresses
parse("1.2.3.4/16"); // this is a single address

static void parse(String addressStr) {
	IPAddress addr = new IPAddressString(addressStr).getAddress();
	System.out.println("count of "+  addressStr + " is " + addr.getCount());
}
```
Output:

    count of 1.2.0.0/16 is 65536
    count of 1.2.3.4/16 is 1

### To get just the address
```java
parseAddress("1.2.0.0/16");
parseAddress("1.2.3.4/16");
		
static void parseAddress(String addressStr) {
	IPAddress addr = new IPAddressString(addressStr).getAddress().getLower();
	System.out.println("count of "+  addressStr + " is " + addr.getCount());
}
```
Output:

    count of 1.2.0.0/16 is 1
    count of 1.2.3.4/16 is 1

Alternatively, you can parse the address separately from the prefix:
```java
parseHostAddress("1.2.0.0/16");
parseHostAddress("1.2.3.4/16");
		
static void parseHostAddress(String addressStr) {
	IPAddressString addrStr = new IPAddressString(addressStr);
	IPAddress addr = addrStr.getHostAddress();
	addr.setPrefixLength(addrStr.getNetworkPrefixLength());
	System.out.println("count of "+  addressStr + " is " + addr.getCount());
}
```
Output:

    count of 1.2.0.0/16 is 1
    count of 1.2.3.4/16 is 1

### To get just the subnet
```java
parseSubnet("1.2.0.0/16");
parseSubnet("1.2.3.4/16");

static void parseSubnet(String str) {
	IPAddress addr = new IPAddressString(str).getAddress().toPrefixBlock();
	System.out.println("count of "+  str + " is " + addr.getCount());
}
```
Output:

    count of 1.2.0.0/16 is 65536
    count of 1.2.3.4/16 is 65536

Note that the above works the same way with IPv6 prefixed address strings.

## [Check if Multicast](https://stackoverflow.com/questions/47336006/is-there-a-java-library-that-validates-a-multicast-address/54085573#54085573)
```java
static void isMulticast(String addressStr) {
	IPAddressString addrString = new IPAddressString(addressStr);
	IPAddress addr = addrString.getAddress();
	boolean result = addr.isMulticast();
	System.out.println(addr +  " is multicast " + result);
}

isMulticast("224.0.0.0/4");
isMulticast("ff00::/64");
isMulticast("224-239.0.0.1-5");
isMulticast("1.0.0.0/4");
isMulticast("fe::/64");
```

Output:

    224.0.0.0/4 is multicast true
    ff00::/64 is multicast true
    224-239.0.0.1-5 is multicast true
    1.0.0.0/4 is multicast false
    fe::/64 is multicast false

## [Check if Subnet contains Address or Subnet](https://stackoverflow.com/questions/577363/does-anyone-know-a-java-component-to-check-if-ip-address-is-from-particular-netw/54085333#54085333)
Containment and equality checks work the same regardless of whether something is a subnet or address.  In the example IPAddressString is used.  The same operations are available from IPAddress, but IPAddress object creation is not always necessary when using IPAddressString to check. 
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

## [Check if Address or Subnet Falls within Arbitrary Address Range](https://stackoverflow.com/questions/4256438/calculate-whether-an-ip-address-is-in-a-specified-range-in-java/59622497#59622497)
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

## [Iterate through Subnet](https://stackoverflow.com/a/55263916/6801443)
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

    1: 192.168.5.0/24
    2: 192.168.5.1/24
    3: 192.168.5.2/24
    skipping...
    254: 192.168.5.253/24
    255: 192.168.5.254/24
    256: 192.168.5.255/24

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
		int i = 0;
		for(IPAddress addr: subnet.getIterable()) {
			System.out.println(++i + ": " + addr);
		}
	} else {
		IPAddress lower = subnet.getLower();
		IPAddress upper = subnet.getUpper();
		for(int increment = 0; increment < edgeCount; increment++) {
			System.out.println((increment + 1) + ": " +
				lower.increment(increment));
		}
		System.out.println("skipping...");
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

    1: 2001:db8:abcd:12::/64
    2: 2001:db8:abcd:12::1/64
    3: 2001:db8:abcd:12::2/64
    skipping...
    18446744073709551614: 2001:db8:abcd:12:ffff:ffff:ffff:fffd/64
    18446744073709551615: 2001:db8:abcd:12:ffff:ffff:ffff:fffe/64
    18446744073709551616: 2001:db8:abcd:12:ffff:ffff:ffff:ffff/64

## Sequential or Parallel Operations on Subnets using Streams
The output for the example shows the worker threads in use for parallel processing.
```java
boolean inParallel = true;
operate("1.2.3.8/29", inParallel);
operate("::/124", inParallel);

static void operate(String str, boolean inParallel) {
	forEach(str, inParallel, (addr) -> {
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

## Convert Subnet Members to Integers using Filter, Map and Collect Stream Operations
In this example, subnets are first filtered as IPv4 or IPv6, then IPv4 operations use longs while IPv6 operations use BigInteger to provide the integer values.
```java
boolean inParallel = true;
collectInts(new String[] {"1.2.3.8/29", "2.2.3.8/29", "::/124", "1::/124"},
	inParallel);
	
static Stream<? extends IPAddress> toStream(List<? extends IPAddress> subnetList,
		boolean inParallel) {
	Stream<? extends IPAddress> joinedStream =
		AddressComponentRange.stream(IPAddress::stream, subnetList);
	if(inParallel) {
		joinedStream = joinedStream.parallel();
	}
	return joinedStream;
}
	
static void collectInts(String strs[], boolean inParallel) {
	System.out.println("Converting to integers the following " + strs.length +
		" subnets: " + Arrays.asList(strs));
	List<? extends IPAddress> subnets = 
			Arrays.stream(strs).
			map(IPAddressString::new).
			map(IPAddressString::getAddress).
			collect(Collectors.toList());
	List<Long> ipv4s = toStream(subnets, inParallel).
			filter(IPAddress::isIPv4).
			map(IPAddress::toIPv4).
			mapToLong(IPv4Address::longValue).boxed().
			collect(Collectors.toList());
	List<BigInteger> ipv6s = toStream(subnets, inParallel).
			filter(IPAddress::isIPv6).
			map(IPAddress::getValue).
			collect(Collectors.toList());
	System.out.println("IPv4 addresses as unsigned ints: " + ipv4s);
	System.out.println("IPv6 addresses as unsigned ints: " + ipv6s);
}
```
Output:

    Converting to integers the following 4 subnets: [1.2.3.8/29, 2.2.3.8/29, ::/124, 1::/124]
    IPv4 addresses as unsigned ints: [16909064, 16909065, 16909066, 16909067, 16909068, 16909069, 16909070, 16909071, 33686280, 33686281, 33686282, 33686283, 33686284, 33686285, 33686286, 33686287]
    IPv6 addresses as unsigned ints: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 5192296858534827628530496329220096, 5192296858534827628530496329220097, 5192296858534827628530496329220098, 5192296858534827628530496329220099, 5192296858534827628530496329220100, 5192296858534827628530496329220101, 5192296858534827628530496329220102, 5192296858534827628530496329220103, 5192296858534827628530496329220104, 5192296858534827628530496329220105, 5192296858534827628530496329220106, 5192296858534827628530496329220107, 5192296858534827628530496329220108, 5192296858534827628530496329220109, 5192296858534827628530496329220110, 5192296858534827628530496329220111]



## [From Start and End Address, Get a Minimal List of CIDR Blocks Spanning the Range](https://stackoverflow.com/questions/33443914/how-to-convert-ip-address-range-to-cidr-in-java/54602781#54602781)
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

## [Merge a List of Addresses or Subnets into a Minimal List of CIDR Blocks](https://stackoverflow.com/questions/46584725/java-code-library-to-merge-continous-cidr-blocks/57828684#57828684)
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

## [Break a CIDR Prefix Block into Direct Component Blocks](https://stackoverflow.com/questions/558038/ipv4-ipv6-network-calculations-and-validation-for-java/40079805#40079805)

Starting with a prefix block subnet, you can increase the prefix length of the subnet, while not changing the address values themselves.  Then the set of addresses have multiple different prefixes.  Then you can iterate through those prefix blocks.

```java
sortedSet("192.168.0.0/28", 2);
	
static void sortedSet(String original, int bitShift) {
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

## [Iteratively Break a CIDR Prefix Block into Component Blocks](https://github.com/seancfoley/IPAddress/issues/17)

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

## Derive New Subnet from Existing CIDR Subnet
The examples above iterate through prefixes, but if you want to derive a specific one:
```java
static void adjustSubnet(String original, int bitShift, String additionalPrefStr) {
	IPAddress subnet = new IPAddressString(original).getAddress();
	IPAddress additionalPrefix = new IPAddressString(additionalPrefStr).
		getAddress();
	IPAddress newSubnet = subnet.adjustPrefixLength(bitShift);
	IPAddress specifiedSubnet = newSubnet.bitwiseOr(additionalPrefix, true);
	System.out.println("original block: " + subnet + " with count " +
		subnet.getCount());
	System.out.println("prefix length increased by " + bitShift + ": " +
		newSubnet + " with count " + newSubnet.getCount());
	System.out.println("inserted additional prefix " + specifiedSubnet +
		" with count " + specifiedSubnet.getCount());
	IPAddress originalSubnet = specifiedSubnet.adjustPrefixLength(-bitShift);
	System.out.println("back to original " + originalSubnet + " with count " +
		originalSubnet.getCount() + "\n");
}

adjustSubnet("192.168.0.0/28", 2, "0.0.0.12");
adjustSubnet("2001:0db8:85a3::/64", 3, "0:0:0:0:e000::");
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

## Produce a Variety of Strings of an Address for Text Search
```java
strings("ffff::a000:0/108");
strings("ffff::8fff:ffff:0:ffff");	

static void strings(String str) {
	IPAddress addr = new IPAddressString(str).getAddress();
	String strings[] = addr.toStandardStrings();
	HashSet<String> stringSet = new HashSet<String>();
	Collections.addAll(stringSet, strings);
	System.out.println(stringSet.size() + " strings:\n" + 
		toString(stringSet) + '\n');
}
	
static String toString(Set<String> s) {
	Iterator<String> it = s.iterator();
	StringBuilder sb = new StringBuilder();
	if (it.hasNext()) {
		sb.append(it.next());
		while(it.hasNext()) {
			sb.append(",\n");
			sb.append(it.next());
		}
	}
	return sb.toString();
}
```
Output:

    18 strings:
    ffff:0000:0000:0000:0000:0000:160.000.000.000/108,
    FFFF:0:0:0:0:0:160.000.000.000/108,
    FFFF:0:0:0:0:0:A000:0/108,
    ffff::a000:0/108,
    FFFF::160.000.000.000/108,
    FFFF:0000:0000:0000:0000:0000:160.000.000.000/108,
    FFFF:0000:0000:0000:0000:0000:160.0.0.0/108,
    ffff::160.0.0.0/108,
    FFFF::160.0.0.0/108,
    ffff:0:0:0:0:0:160.000.000.000/108,
    FFFF::A000:0/108,
    ffff:0000:0000:0000:0000:0000:160.0.0.0/108,
    FFFF:0:0:0:0:0:160.0.0.0/108,
    ffff:0:0:0:0:0:a000:0/108,
    ffff:0000:0000:0000:0000:0000:a000:0000/108,
    ffff::160.000.000.000/108,
    FFFF:0000:0000:0000:0000:0000:A000:0000/108,
    ffff:0:0:0:0:0:160.0.0.0/108

    24 strings:
    FFFF:0000:0000:0000:8FFF:FFFF:0000:FFFF,
    ffff::8fff:ffff:0:ffff,
    ffff:0:0:0:8fff:ffff:000.000.255.255,
    FFFF::8FFF:FFFF:000.000.255.255,
    FFFF:0000:0000:0000:8FFF:FFFF:000.000.255.255,
    ffff:0000:0000:0000:8fff:ffff:0000:ffff,
    ffff:0:0:0:8fff:ffff:0.0.255.255,
    ffff:0:0:0:8fff:ffff:0:ffff,
    ffff:0000:0000:0000:8fff:ffff:000.000.255.255,
    FFFF:0000:0000:0000:8FFF:FFFF::FFFF,
    FFFF:0000:0000:0000:8FFF:FFFF:0.0.255.255,
    ffff::8fff:ffff:0000:ffff,
    FFFF:0:0:0:8FFF:FFFF:0.0.255.255,
    ffff:0000:0000:0000:8fff:ffff:0.0.255.255,
    FFFF:0:0:0:8FFF:FFFF:000.000.255.255,
    ffff::8fff:ffff:0.0.255.255,
    FFFF:0:0:0:8FFF:FFFF:0:FFFF,
    ffff:0:0:0:8fff:ffff::ffff,
    FFFF:0:0:0:8FFF:FFFF::FFFF,
    FFFF::8FFF:FFFF:0:FFFF,
    FFFF::8FFF:FFFF:0000:FFFF,
    ffff:0000:0000:0000:8fff:ffff::ffff,
    ffff::8fff:ffff:000.000.255.255,
    FFFF::8FFF:FFFF:0.0.255.255


## [Convert to Binary String](https://stackoverflow.com/questions/47351267/how-to-convert-an-ipv6-address-to-a-binary-string/55326337#55326337)
```java
String str = "2001:0db8:85a3:0000:0000:8a2e:0370:7334";
IPAddressString addrStr = new IPAddressString(str);
IPAddress addr  = addrStr.getAddress();
String binaryStr = addr.toBinaryString();
System.out.println(binaryStr);
```
Output:
	
	00100000000000010000110110111000100001011010001100000000000000000000000000000000100010100010111000000011011100000111001100110100

## [Convert to/from IPv6 Address from/to MAC Address](https://stackoverflow.com/questions/56132467/convert-macaddress-to-ipv6-link-local-in-java)
```java
// start with a /64 prefix and a mac address
IPv6Address subnet = new IPAddressString("1111:2222:3333:4444::/64").
	getAddress().toIPv6();
MACAddress mac = new MACAddressString("aa:bb:cc:dd:ee:ff").getAddress();
		
// break into the components and combine ourselves
IPv6AddressSection prefix = subnet.getNetworkSection();
IPv6AddressSection macConverted = mac.toEUI64IPv6();
IPv6Address converted = new IPv6Address(prefix.append(macConverted));
System.out.println("combined " + subnet + " with " + mac + " resulting in " + 
	converted);

// or use a shortcut
IPv6Address convertedAgain = new IPv6Address(subnet, mac);
System.out.println("combined " + subnet + " with " + mac + " resulting in " + 
	convertedAgain);
				
// back to mac again
MACAddress macAgain = converted.toEUI(false);
System.out.println("extracted " + macAgain);
		
// convert to the link-local IPv6 address
IPv6Address linkLocal = macAgain.toLinkLocalIPv6();
System.out.println("converted " + mac + " to link local " + linkLocal);
```
Output:

    combined 1111:2222:3333:4444::/64 with aa:bb:cc:dd:ee:ff resulting in 1111:2222:3333:4444:a8bb:ccff:fedd:eeff/64
    combined 1111:2222:3333:4444::/64 with aa:bb:cc:dd:ee:ff resulting in 1111:2222:3333:4444:a8bb:ccff:fedd:eeff/64
    extracted aa:bb:cc:dd:ee:ff
    converted aa:bb:cc:dd:ee:ff to link local fe80::a8bb:ccff:fedd:eeff

## [Convert to/from IPv6 address from/to Ascii Base 85 Encoding](https://tools.ietf.org/html/rfc1924)

Storing an IPv6 address, with no scope or zone, takes 16 bytes.  When using ascii chars with conventional notation, it takes anywhere from two bytes ("::") to 45 bytes ("aaaa:bbbb:cccc:dddd:eeee:ffff:255.255.255.255"), typically extending to 39 bytes ("aaa:bbbb:cccc:dddd:eeee:ffff:aaaa:bbbb").  Using a base 85 ascii string takes 20 bytes, not much more than using bytes directly.
```java
IPv6Address addr = new IPAddressString("102:304:506:708:90a:b0c:d0e:fff").
	toAddress().toIPv6();
				
// to bytes and back
bytes = addr.getBytes();
addr = new IPv6Address(bytes);
print(addr, bytes);
		
// to ascii bytes and back
Charset utf8 = StandardCharsets.UTF_8;
String base85Str = addr.toBase85String();
System.out.println("base 85 string is " + base85Str);
bytes = base85Str.getBytes(utf8);
addr = new IPAddressString(new String(bytes, utf8)).toAddress().toIPv6();
print(addr, bytes);
	
static void print(IPAddress addr, byte bytes[]) {
	System.out.println("got " + addr + " from byte[] len " + bytes.length +
		' ' + Arrays.toString(bytes));
}
```
Output:

    got 102:304:506:708:90a:b0c:d0e:fff from byte[] len 16 [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, -1]
    base 85 string is 0O|s)GT}-*WUn!Z$mO4Z
    got 102:304:506:708:90a:b0c:d0e:fff from byte[] len 20 [48, 79, 124, 115, 41, 71, 84, 125, 45, 42, 87, 85, 110, 33, 90, 36, 109, 79, 52, 90]

## [Extend Address Classes for Customized Conversion to/from IPv4 Address from/to IPv6 Address](https://stackoverflow.com/a/49516679/6801443)

You can customize how IPv4/v6 conversion takes place, if you are using a tunneling solution or other IPv4/v6 transition mechanism for managing IPv4/IPv6 integration.  Such conversion methods generally insert an IPv4 address into the lower 4 bytes of a 16-byte IPv6 address.

Here we extend the IPAddress IPv4 and IPv6 address types.  This is not absolutely necessary, you could also simply write routines for conversion using the existing IPv4Address and IPv6Address address types.  But extending the type system allows the conversion to be customized with no calls to external conversion routines required, instead using the built-in toIPv4/v6() methods, with the conversion rules governed by the instances themselves, thus reducing the potential for error.  This also allows the IPv4 addresses converted from IPv6 to remember details about their IPv6 counterparts when converted back to IPv6.

All address creation within the IPAddress library goes through the network address creator instances.
Providing your own network instances allows you to insert your own address types.  You override the address creation methods to create your own address instances.  In the creator types there are a few methods that create address instances, but for the purposes of this example we need override only one method in each, the one used from most places in the library taking an address section as its only argument.  
```java
static IPv4AddressNetwork myIPv4Network = new IPv4AddressNetwork() {
		
	@Override
	protected IPv4AddressCreator createAddressCreator() {
		return new IPv4AddressCreator(myIPv4Network) {
				
			@Override
			public IPv4Address createAddress(
					IPv4AddressSection section) {
				return new MyIPv4Address(section);
			}
		};
	}
};
	
static IPv6AddressNetwork myIPv6Network = new IPv6AddressNetwork() {
		
	@Override
	protected IPv6AddressCreator createAddressCreator() {
		return new IPv6AddressCreator(this) {

			@Override
			public IPv6Address createAddress(
					IPv6AddressSection section) {
				return new MyIPv6Address(section);
			}
		};
	}
};
```
When extending the address classes, you can override the getNetwork, getIPv4Network, and getIPv6Network methods to return your own network instances.  For the purpose of using our customized IPv4/v6 address conversion, we also override the isIPv4/v6Convertible() and toIPv4/v6() methods and put the conversion code in the toIPv4/v6() methods.

The extension of IPv6Address:
```java
static class MyIPv6Address extends IPv6Address {
		
	public MyIPv6Address(IPv6AddressSection section) {
		super(section);
	}
		
	public MyIPv6Address(IPv6AddressSegment segments[]) {
		super(segments);
	}
		
	@Override
	public IPv6AddressNetwork getNetwork() {
		return myIPv6Network;
	}
		
	@Override
	public IPv4AddressNetwork getIPv4Network() {
		return myIPv4Network;
	}
		
	@Override
	public boolean isIPv4Convertible() {
		return isTeredo() ||
				is6To4() ||
				is6Over4() ||
				isIsatap() ||
				isIPv4Translatable() ||
				isLoopback() ||
				super.isIPv4Convertible();
	}
		
	@Override
	public IPv4Address toIPv4() {
		MyIPv4Address result;
		if(isTeredo()) {
			result = new MyIPv4Address(
				~getEmbeddedIPv4Address().intValue());
			result.teredoServer =
				(MyIPv4Address) getEmbeddedIPv4Address(4);
			result.teredoFlags = getSegment(4).getSegmentValue();
			result.teredoPort = ~getSegment(5).getSegmentValue();
			result.isTeredo = true;
		} else if(is6To4()) {
			result = (MyIPv4Address) get6To4IPv4Address();
			result.is6To4 = true;
		} else if(is6Over4()) {
			result = (MyIPv4Address) getEmbeddedIPv4Address();
			result.is6Over4 = true;
		} else if(isIsatap()) {
			result = (MyIPv4Address) getEmbeddedIPv4Address();
			result.isIsatap = true;
		} else if(isIPv4Translatable()) {
			result = (MyIPv4Address) getEmbeddedIPv4Address();
			result.isIPv4Translatable = true;
		} else if(isLoopback()) {
			return getIPv4Network().getLoopback();
		} else {
			result = (MyIPv4Address) super.toIPv4();
			if(result != null) {
				result.isIPv4Mapped = true;
			}
		}
		return result;
	}
		
	private String typeStr() {
		return isTeredo() ? "Teredo " : 
			is6To4() ? "6 To 4 " : 
			is6Over4() ? "6 Over 4 " : 
			isIsatap() ? "Isatap " : 
			isIPv4Translatable() ? "IPv4-translated " :
			isLoopback() ? "loopback " :
			isIPv4Mapped() ? "IPv4-mapped " : "";
	}
		
	@Override
	public String toString() {
		return typeStr() + getClass().getSimpleName() + ' ' +
			super.toString();
	}
}
```
The extension of IPv4Address:
```java	
static class MyIPv4Address extends IPv4Address {
	boolean isTeredo, is6To4, is6Over4, isIsatap, isIPv4Translatable,
		isIPv4Mapped;
	int teredoFlags, teredoPort;
	MyIPv4Address teredoServer;
		
	public MyIPv4Address(IPv4AddressSection section) {
		super(section);
	}
		
	public MyIPv4Address(int address) {
		super(address);
	}
		
	@Override
	public IPv4AddressNetwork getNetwork() {
		return myIPv4Network;
	}
		
	@Override
	public IPv6AddressNetwork getIPv6Network() {
		return myIPv6Network;
	}
		
	@Override
	public boolean isIPv6Convertible() {
		// we can always convert, it is just a matter of how
		return true;
	}
		
	@Override
	public IPv6Address toIPv6() {
		if(isTeredo || is6To4 || is6Over4 || isIsatap || 
				isIPv4Translatable) {
			return convert();
		} else if(isLoopback()) {
			return getIPv6Network().getLoopback();
		}
		return super.toIPv6();
	}
		
	private IPv6Address convert() {
		IPv6AddressCreator creator = getIPv6Network().getAddressCreator();
		IPv6AddressSegment zero = creator.createSegment(0);
		IPv6AddressSegment segs[];
		if(isTeredo) {
			segs = new IPv6AddressSegment[
				IPv6Address.MIXED_ORIGINAL_SEGMENT_COUNT];
			segs[0] = creator.createSegment(0x2001);
			segs[1] = zero;
			segs[2] = teredoServer.getSegment(0).
				join(creator, teredoServer.getSegment(1));
			segs[3] = teredoServer.getSegment(2).
				join(creator, teredoServer.getSegment(3));
			segs[4] = creator.createSegment(teredoFlags);
			segs[5] = creator.createSegment(~teredoPort);
			IPv4Address embeddedAddress =
				new MyIPv4Address(~intValue());
			return embeddedAddress.getIPv6Address(segs);
		} else if(is6Over4) {
			segs = new IPv6AddressSegment[
				IPv6Address.MIXED_ORIGINAL_SEGMENT_COUNT];
			segs[1] = segs[2] = segs[3] = segs[4] = segs[5] = zero;
			segs[0] = creator.createSegment(0xfe80);
			return getIPv6Address(segs);
		} else if(isIsatap) {
			segs = new IPv6AddressSegment[
				IPv6Address.MIXED_ORIGINAL_SEGMENT_COUNT];
			segs[1] = segs[2] = segs[3] = segs[4] = zero;
			segs[0] = creator.createSegment(0xfe80);
			segs[5] = creator.createSegment(0x5efe);
			return getIPv6Address(segs);
		} else if(isIPv4Translatable) {
			segs = new IPv6AddressSegment[
				IPv6Address.MIXED_ORIGINAL_SEGMENT_COUNT];
			segs[0] = segs[1] = segs[2] = segs[3] = segs[5] = zero;
			segs[4] = creator.createSegment(0xffff);
			return getIPv6Address(segs);
		} else if(is6To4) {
			segs = new IPv6AddressSegment[IPv6Address.SEGMENT_COUNT];
			segs[0] = creator.createSegment(0x2002);
			segs[1] = getSegment(0).join(creator, getSegment(1));
			segs[2] = getSegment(2).join(creator, getSegment(3));
			segs[3] = segs[4] = segs[5] = segs[6] = segs[7] = zero;
			return new MyIPv6Address(segs);
		}
		return null;
	}
		
	@Override
	public String toString() {
		return getClass().getSimpleName() + ' ' + super.toString();
	}
}
```
String parameters allow you to select the network to use for address creation:
```java	
static final IPAddressStringParameters params =
	new IPAddressStringParameters.Builder().
		getIPv6AddressParametersBuilder().
			setNetwork(myIPv6Network).getParentBuilder().
		getIPv4AddressParametersBuilder().
			setNetwork(myIPv4Network).getParentBuilder().
	toParams();
```
We extend IPAddressString for our own type that will always use the configured string parameters:
```java
static class MyIPAddressString extends IPAddressString {
	public MyIPAddressString(String addr) {
		super(addr, params);
	}
}
```
Here we show some sample code demonstrating the conversion.  We show both the default standard conversion provided by IPAddress that uses IPv4-mapped IPv6 addresses, and we show the custom types using their own conversion.
```java
String addressStrs[] = {
	"1.2.3.4",
	"::ffff:a:b", // IPv4-mapped
	"a:b:c:d:e:f:a:b",
	"::1",
	"2002:c000:0204::", // 6 to 4 192.0.2.4
	"2001:0000:4136:e378:8000:63bf:3fff:fdd2", // Teredo, 192.0.2.45
	"fe80::192.0.2.142", // 6 over 4
	"::ffff:0:192.0.2.4", // IPv4-translatable
	"fe80::0000:5efe:192.0.2.143" // Isatap
};
System.out.println("Using standard IPv4-mapped conversion");
for(String addrStr : addressStrs) {
	convert(addrStr, IPAddressString::new);
}
System.out.println("\n\nUsing customized conversion");
for(String addrStr : addressStrs) {
	convert(addrStr, MyIPAddressString::new);
}

static void convert(String str, Function<String, IPAddressString> creator) {
	IPAddress address = creator.apply(str).getAddress();
	if(address.isIPv4()) {
		convertAndBack(address, IPAddress::toIPv6, IPAddress::toIPv4);
	} else {
		convertAndBack(address, IPAddress::toIPv4, IPAddress::toIPv6);
	}
}
	
static void convertAndBack(IPAddress addr, UnaryOperator<IPAddress> converter,
		UnaryOperator<IPAddress> converterBack) {
	System.out.println("\nstarting with " + addr);
	addr = converter.apply(addr);
	if(addr != null) {
		System.out.println("converted to " + addr);
		addr = converterBack.apply(addr);
		if(addr != null) {
			System.out.println("converted back to " + addr);
		} else {
			System.out.println("not convertible back");
		}
	} else {
		System.out.println("not convertible");
	}
}
```
Output:

    Using standard IPv4-mapped conversion

    starting with 1.2.3.4
    converted to ::ffff:102:304
    converted back to 1.2.3.4

    starting with ::ffff:a:b
    converted to 0.10.0.11
    converted back to ::ffff:a:b

    starting with a:b:c:d:e:f:a:b
    not convertible

    starting with ::1
    not convertible

    starting with 2002:c000:204::
    not convertible

    starting with 2001:0:4136:e378:8000:63bf:3fff:fdd2
    not convertible

    starting with fe80::c000:28e
    not convertible

    starting with ::ffff:0:c000:204
    not convertible

    starting with fe80::5efe:c000:28f
    not convertible


    Using customized conversion

    starting with MyIPv4Address 1.2.3.4
    converted to IPv4-mapped MyIPv6Address ::ffff:102:304
    converted back to MyIPv4Address 1.2.3.4

    starting with IPv4-mapped MyIPv6Address ::ffff:a:b
    converted to MyIPv4Address 0.10.0.11
    converted back to IPv4-mapped MyIPv6Address ::ffff:a:b

    starting with MyIPv6Address a:b:c:d:e:f:a:b
    not convertible

    starting with loopback MyIPv6Address ::1
    converted to MyIPv4Address 127.0.0.1
    converted back to loopback MyIPv6Address ::1

    starting with 6 To 4 MyIPv6Address 2002:c000:204::
    converted to MyIPv4Address 192.0.2.4
    converted back to 6 To 4 MyIPv6Address 2002:c000:204::

    starting with Teredo MyIPv6Address 2001:0:4136:e378:8000:63bf:3fff:fdd2
    converted to MyIPv4Address 192.0.2.45
    converted back to Teredo MyIPv6Address 2001:0:4136:e378:8000:63bf:3fff:fdd2

    starting with 6 Over 4 MyIPv6Address fe80::c000:28e
    converted to MyIPv4Address 192.0.2.142
    converted back to 6 Over 4 MyIPv6Address fe80::c000:28e

    starting with IPv4-translated MyIPv6Address ::ffff:0:c000:204
    converted to MyIPv4Address 192.0.2.4
    converted back to IPv4-translated MyIPv6Address ::ffff:0:c000:204

    starting with Isatap MyIPv6Address fe80::5efe:c000:28f
    converted to MyIPv4Address 192.0.2.143
    converted back to Isatap MyIPv6Address fe80::5efe:c000:28f

In the output, you can see the standard conversion co-existing with the customized conversion, since it is governed by the address types, starting with either IPAddressString or MyIPAddressString.  With the customized conversion, the IPv4 addresses "remember" the conversion to use to go back to their IPv6 counterparts.

## Write/Read Addresses to/from Direct Byte Buffer in Native Byte Order

Addresses transmitted across a network as multi-byte integers, such as in the header of an IPv4 or IPv6 packet, are in network byte order (big endian), the IP protocol standard ordering of bytes for multi-byte integers.

IPAddress uses the same ordering for segments, byte arrays and integers, much like java.net.InetAddress.

When using a native integer on a little-endian machine, or any other address value in little-endian byte order, you can switch the byte order before writing, or after reading.  Most architectures in widespread use today use little-endian, whether Intel/AMD (MacOs or Windows), ARM (supports both, but most devices using ARM are little-endian), IBM Power (was big-endian but now little), so doing the byte reversal between network and native architecture is common.

The example separates IPv4 from IPv6, writes each set to a byte buffer in native byte order, then reads the addresses back in again from each buffer.
```java
IPAddressString ipAddrStrings[] = getAddressStrings(
	"1.2.3.4", 
	"1:2:3:4:5:6:7:8",
	"127.0.0.1",
	"::1");
ByteBuffer ipv4Bytes = writeToBuffer(filterIPv4(ipAddrStrings));
ByteBuffer ipv6Bytes = writeToBuffer(filterIPv6(ipAddrStrings));
IPAddress ipv4Addresses[] = readFromBuffer(getBufferBytes(ipv4Bytes), 
	IPv4Address.BYTE_COUNT);
IPAddress ipv6Addresses[] = readFromBuffer(getBufferBytes(ipv6Bytes), 
	IPv6Address.BYTE_COUNT);
System.out.println("IPv4: " + Arrays.asList(ipv4Addresses));
System.out.println("IPv6: " + Arrays.asList(ipv6Addresses));

static IPAddressString[] getAddressStrings(String ...addrStr) {
	return Arrays.stream(addrStr).
		map(str -> new IPAddressString(str)).
		toArray(IPAddressString[]::new);
}
	
static IPv4Address[] filterIPv4(IPAddressString ipAddrStrs[]) {
	return Arrays.stream(ipAddrStrs).
		filter(ipAddrStr -> ipAddrStr.isIPv4()).
		map(ipAddrStr -> ipAddrStr.getAddress().toIPv4()).
		toArray(IPv4Address[]::new);
}
	
static IPv6Address[] filterIPv6(IPAddressString ipAddrStrs[]) {
	return Arrays.stream(ipAddrStrs).
		filter(ipAddrStr -> ipAddrStr.isIPv6()).
		map(ipAddrStr -> ipAddrStr.getAddress().toIPv6()).
		toArray(IPv6Address[]::new);
}
	
static ByteBuffer writeToBuffer(IPv4Address ipv4Addresses[]) {
	ByteBuffer buf = ByteBuffer.allocateDirect(
		ipv4Addresses.length * IPv4Address.BYTE_COUNT);
	buf.order(ByteOrder.nativeOrder()); // use correct order when writing ints
	for(IPv4Address addr : ipv4Addresses) {
		buf.putInt(addr.intValue());
	}
	return buf;
}

static ByteBuffer writeToBuffer(IPv6Address ipv6Addresses[]) {
	int addressByteSize = IPv6Address.BYTE_COUNT;
	ByteBuffer buf = ByteBuffer.allocateDirect(
		ipv6Addresses.length * addressByteSize);
	boolean isLittleEndian = 
		ByteOrder.nativeOrder() == ByteOrder.LITTLE_ENDIAN;
	byte bytes[] = new byte[addressByteSize];
	for(IPAddress addr : ipv6Addresses) {
		if(isLittleEndian) {
			addr = addr.reverseBytes();
		}
		addr.getBytes(bytes);
		buf.put(bytes);
	}
	return buf; 
}

static IPAddress[] readFromBuffer(byte bytes[], int addressByteCount) {
	IPAddressGenerator generator = new IPAddressGenerator();
	IPAddress result[] = new IPAddress[bytes.length / addressByteCount];
	boolean isLittleEndian = ByteOrder.nativeOrder() == ByteOrder.LITTLE_ENDIAN;
	for(int i = 0, j = i + addressByteCount, k = 0; i < bytes.length; 
			i = j, j += addressByteCount, k++) {
		IPAddress addr = generator.from(bytes, i, j);
		if(isLittleEndian) {
			addr = addr.reverseBytes();
		}
		result[k] = addr;
	}
	return result;
}
	
static byte[] getBufferBytes(ByteBuffer buffer) {
	buffer.rewind();
	byte bytes[];
	if(buffer.hasArray()) {
		bytes = buffer.array();
	} else {
		bytes = new byte[buffer.remaining()];
		buffer.get(bytes);
	}
	return bytes;
}
```
Output:

    IPv4: [1.2.3.4, 127.0.0.1]
    IPv6: [1:2:3:4:5:6:7:8, ::1]