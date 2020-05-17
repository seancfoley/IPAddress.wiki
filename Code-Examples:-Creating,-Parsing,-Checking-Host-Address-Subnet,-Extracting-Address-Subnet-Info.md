* [Parse IP Address or Subnet String](#parse-ip-address-or-subnet-string)  
* [Parse Prefixed IP Address String as Subnet or IP Address](#parse-prefixed-as-subnet-or-ip-address)  
* [Parse and Check if String is an IP Address or Host Name](#parse-and-check-if-string-is-an-ip-address-or-host-name)   
* [Parse Socket Address](#parse-socket-address)
* [Convert to/from byte[], int, BigInteger or InetAddress](#convert-tofrom-bytes-int-biginteger-or-inetaddress)
* [Get Prefix Length, Network Mask, Network Address, Version, Subnet Size and Segments from CIDR Address or Subnet](#get-prefix-length-network-mask-network-address-version-subnet-size-and-segments-from-CIDR-address-or-subnet)
* [Check if Multicast](#check-if-multicast)

## [Parse IP Address or Subnet String](https://stackoverflow.com/a/39355410/6801443)

Parses representations of IPv6 and IPv4 addresses and subnets.  For a list of supported formats, see [javadoc for IPAddressString](https://seancfoley.github.io/IPAddress/IPAddress/apidocs/inet/ipaddr/IPAddressString.html) or the [docs](https://seancfoley.github.io/IPAddress/#_Toc525135533) and [docs examples](https://seancfoley.github.io/IPAddress/#_Toc525135535)

### *Java*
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
### *Kotlin*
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

### *To get just the address*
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

### *To get just the subnet*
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


