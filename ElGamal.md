# Key generation
## Finding a generator g for Gq
`
static BigInteger findGeneratorForGq(Primes primes) {
        // Sets g to random number in range [1;p-1]
        BigInteger g = getRandomNumModN(primes.getP());

        // Lemma 4 pp. 6
        BigInteger exponent2 = primes.getP().subtract(BigInteger.ONE).divide(new BigInteger("2"));
        BigInteger exponentQ = primes.getP().subtract(BigInteger.ONE).divide(primes.getQ());

        //g is a generator for Z*p iff g^((p-1)/2) != 1 AND g^((p-1)/q) != 1
        // While g^((p-1)/2) != 1 AND g^((p-1)/q) != 1
        while (!(g.modPow(exponent2, primes.getP()).compareTo(BigInteger.ONE) == 0) && !(g.modPow(exponentQ, primes.getP()).compareTo(BigInteger.ONE) == 0)) {
            g = getRandomNumModN(primes.getP());
        }

        // pp. 9
        return g.pow(2);
    }
`