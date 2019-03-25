[Checking if multicast](https://stackoverflow.com/questions/47336006/is-there-a-java-library-that-validates-a-multicast-address/54085573#54085573)

    isMulticast("224.0.0.0/4");
    isMulticast("ff00::/64");
    isMulticast("224-239.0.0.1-5");
    isMulticast("1.0.0.0/4");
    isMulticast("fe::/64");

    static void isMulticast(String addressStr) {
		IPAddressString addrString = new IPAddressString(addressStr);
		IPAddress addr = addrString.getAddress();
		boolean result = addr.isMulticast();
		System.out.println(addr +  " is multicast " + result);
	}

Output:

    224.0.0.0/4 is multicast true
    ff00::/64 is multicast true
    224-239.0.0.1-5 is multicast true
    1.0.0.0/4 is multicast false
    fe::/64 is multicast false

