leet code 2:

class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {

        ListNode dummy = new ListNode(0);
        ListNode epo = dummy;

        int take = 0;

        while(l1 != null || l2 != null || take != 0){
            int sum =take;
            if(l1 != null){
                sum+=l1.val;
                l1=l1.next;
            }
            if(l2!=null){
                sum+=l2.val;
                l2=l2.next;
            }
            take = sum/10;

            int digit=sum%10;

            epo.next=new ListNode(digit);
            epo=epo.next;
        }
        return dummy.next;
    }
}
