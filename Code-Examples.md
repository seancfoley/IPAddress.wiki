[Checking if multicast](https://stackoverflow.com/questions/47336006/is-there-a-java-library-that-validates-a-multicast-address/54085573#54085573)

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

    

Output:

    224.0.0.0/4 is multicast true
    ff00::/64 is multicast true
    224-239.0.0.1-5 is multicast true
    1.0.0.0/4 is multicast false
    fe::/64 is multicast false

[Converting to Binary String](https://stackoverflow.com/questions/47351267/how-to-convert-an-ipv6-address-to-a-binary-string/55326337#55326337)

	String str = "2001:0db8:85a3:0000:0000:8a2e:0370:7334";

	IPAddressString addrStr = new IPAddressString(str);
	IPAddress addr  = addrStr.getAddress();
	String binaryStr = addr.toBinaryString();
	System.out.println(binaryStr);

Output:

	00100000000000010000110110111000100001011010001100000000000000000000000000000000100010100010111000000011011100000111001100110100



