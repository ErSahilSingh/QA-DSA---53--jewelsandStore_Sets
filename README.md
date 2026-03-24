# QA-DSA---53--jewelsandStore_Sets

var numJewelsInStones = function(jewels, stones) {
    let jset= new Set()
    let count=0
    for(let i=0;i<jewels.length;i++){
        jset.add(jewels[i])
    }

    for(let i=0;i<stones.length;i++){
        if(jset.has(stones[i])){
            ++count
        }
    }
    return count
};
