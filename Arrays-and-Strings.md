```javascript
function RunCCIArraysNStrings() {
    // console.log(isUniqueAscii("hello"));
    // console.log(isUniqueAscii("hwelo"));

    // console.log(isUniqueBitVector("hello"));
    // console.log(isUniqueBitVector("hwelo"));

    // console.log(permutationSort("dog  ", "god  "));
    // console.log(permutationSort("dog ", "goj "));

    // console.log(permutationHash("dog  ", "god  "));
    // console.log(permutationHash("dog ", "goj "));
    //replaceSpaces("Mr John Smith    ", 13);

    console.log(isPermutationOfPalindrome("Tact Coa"));
}
```

# Permutation Palindrome
```javascript
//check str is permutation of a palindrome
// we dont need to generate all permutations here.
//all character should appear even times or only one can be odd
function isPermutationOfPalindrome(str) {
    str = str.toLowerCase();
    let charFreqTable = buildCharacterFrequency(str);
    let foundOdd = false;

    for (let count of charFreqTable) {
        if (count % 2 == 1) {
            if (foundOdd) {
                return false;
            }
            foundOdd = true;
        }
    }
    return true;

}

function buildCharacterFrequency(str) {
    let table = new Array(26);
    table.fill(0);
    for (let i = 0; i < str.length; i++) {
        let chCode = getCharacterNumber(str[i]);
        if (chCode != -1) {
            table[chCode]++;
        }
    }
    return table;
}

function getCharacterNumber(c) {
    let asciiOfa = "a".charCodeAt(0);//97
    let asciiOfz = "z".charCodeAt(0);

    let chCode = c.charCodeAt(0);//a = 97, b = 98
    let val = chCode - asciiOfa;//a = 0, b = 1, c = 2

    if (chCode >= asciiOfa && chCode <= asciiOfz) {
        return val;
    }
    return -1;
}
```

# Replace space
```javascript
function replaceSpaces(str, truelength) {
    console.log(str);

    let index = str.length;//%20 = 3 but space is already there
    let i = truelength - 1;
    let chArray = str.split('');
    while (i >= 0) {
        if (str[i] == ' ') {
            chArray[index - 1] = '0';
            chArray[index - 2] = '2';
            chArray[index - 3] = '%';
            index = index - 3;
        }
        else {
            chArray[index - 1] = chArray[i];
            index--;
        }

        i--;
    }
    console.log(chArray.join(''));
}
```


# Unique

```javascript
function isUniqueAscii(str) {
    // if we assume input contains only ascii characters then 
    if (str.length > 128) {
        return false;
    }

    let arr = new Array(128);
    arr.fill(false);

    for (let i = 0; i < str.length; i++) {
        let chCode = str.charCodeAt(i);
        if (!arr[chCode]) {
            arr[chCode] = true;
        }
        else {
            return false;
        }
    }
    return true;
}
```

```javascript
function isUniqueBitVector(str) {
    let checker = 0; // 32 bits
    let asciiOfa = "a".charCodeAt(0);//97

    for (let i = 0; i < str.length; i++) {
        let chCode = str.charCodeAt(i);//a = 97, b = 98
        let val = chCode - asciiOfa;//a = 0, b = 1, c = 2
        if ((checker & (1 << val)) > 0) {
            return false;
        }
        checker |= (1 << val);
    }
    return true;
}
```

# permutation

```javascript
function permutationSort(s, t) {
    if (s.length != t.length) {
        return false;
    }

    let str1 = sortString(s);
    let str2 = sortString(t);
    return str1 === str2;
}

function sortString(s) {
    let chArray = s.split('');
    chArray.sort();
    return chArray.join('');
}
```

```javascript
function permutationHash(s, t) {
    if (s.length != t.length) {
        return false;
    }

    let letters = new Array(128); //ASCII assumption
    letters.fill(0);

    for (let i = 0; i < s.length; i++) {//count number of each letter in s
        let chCode = s.charCodeAt(i);//a = 97, b = 98
        letters[chCode]++;
    }

    for (let i = 0; i < t.length; i++) {//count number of each letter in t
        let chCode = t.charCodeAt(i);//a = 97, b = 98
        letters[chCode]--;
        if (letters[chCode] < 0) {
            return false;
        }
    }
    return true;
}
```