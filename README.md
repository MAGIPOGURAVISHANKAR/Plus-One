# Plus-One
class Solution:  def plusOne(self,d):   for i in range(len(d)-1,-1,-1):    d[i]+=1    if d[i]&lt;10:return d    d[i]=0   return[1]+d
