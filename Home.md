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



def transpose_chunks(s, keysize):
    chunks = [s[i:i+keysize] for i in xrange(0, len(s), keysize)]
    transposed_chunks = [[chunk[i] for chunk in chunks if len(chunk) > i] for i in xrange(len(chunks[0]))]
    return transposed_chunks

def rev_single_xor(s, i):
    return "".join([chr(ord(c)^i) for c in s])

def score(s, i):
    return sum(frequency_dict.get(chr(ord(c)^i), 0) for c in s)

def solve_single_xor(s):
    scored_pairs = []
    for i in xrange(255):
        scored_pairs.append((score(s, i), rev_single_xor(s, i), i))
    return sorted(scored_pairs)[-1]

#takes an int
def rev_rep_xor(s, key):
    restored = []
    for i in xrange(len(s)):
        restored.append(chr(ord(s[i])^key[i%len(key)]))
    return "".join(restored)


frequencies = "aeorisn1tl2md0cp3hbuk45g9687yfwjvzxqASERBTMLNPOIDCHGKFJUWYVZQX"
frequencies = "etaoinshrdlcumwfgypbvkjxqz"
frequency_dict = {frequencies[i]: len(frequencies)-i for i in xrange(len(frequencies))}


def main():
    min_dist, keysize = find_keysize(string)
    t_chunks = transpose_chunks(string, keysize)
    solution_triplets = []
    key = []
    for chunk in t_chunks:
        solution_triplets.append(solve_single_xor(chunk))
        key.append(solve_single_xor(chunk)[2])
    print key
    cracked = rev_rep_xor(string, key)
    print "".join(cracked)

#main()

