#!/efs/dist/python/core/2.7.11/exec/bin/python

def hamming_weight(x):
    return bin(x).count('1')

def hamming_dist(s1, s2):
    diff_bits = [ord(c1)^ord(c2) for c1,c2 in zip(s1, s2)]
    return sum(hamming_weight(x) for x in diff_bits)

def binary(s):
    return ''.join([bin(ord(c)) for c in s])

#doesn't work for input "this is a test"
def find_keysize(s):
    min_dist = 2**20
    for keysize in xrange(2,40):
        if keysize > len(s):
            print "too large, stopping search"
            break
        normalized_dist1 = hamming_dist(s[:keysize], s[keysize:keysize*2])/float(keysize)
        normalized_dist2 = hamming_dist(s[keysize*2:keysize*3], s[keysize*3:keysize*4])/float(keysize)
        avg_norm_dist = (normalized_dist1 + normalized_dist2)/2.0
        if avg_norm_dist < min_dist:
            print binary(s[:keysize]), binary(s[keysize:keysize*2])
            print binary(s[keysize*2:keysize*3]), binary(s[keysize*3:keysize*4])
            print normalized_dist1, normalized_dist2, avg_norm_dist, keysize
            min_dist = avg_norm_dist
            final_keysize = keysize
    return final_keysize

#try alternative method
def find_keysize2(s):
    min_dist = 2**20
    distances = []
    for keysize in xrange(2,40):
        if keysize > len(s):
            print "too large, stopping search"
            break
        normalized_dist = hamming_dist(s[:keysize], s[keysize:keysize*2])
        print binary(s[:keysize]), binary(s[keysize:keysize*2])
        distances.append((normalized_dist, keysize))
    return sorted(distances)
