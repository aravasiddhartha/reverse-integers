class Solution(object):
    def reverse(self, x):
        """
        :type x: int
        :rtype: int
        """
        sign = 1 if x >= 0 else -1
        x_abs = abs(x)
        rev = 0
        
        INT_MAX = 2**31 - 1
        INT_MIN = -2**31
        
        while x_abs:
            pop = x_abs % 10
            x_abs //= 10
            
            # Check for overflow before actually appending the digit
            if rev > INT_MAX // 10 or (rev == INT_MAX // 10 and pop > INT_MAX % 10):
                return 0
            
            rev = rev * 10 + pop
        
        return sign * rev
