FilterPipes pass an object along, unchanged, if it satisfies certain criteria. This particular example checks to see if an integer is larger than ten. If so, the integer is passed along. If not, the pipe sends out null.

    public class LargerThan10Pipe extends FilterPipe<Integer> {
        @Override
        public Integer ingest(Integer integer) {
            return integer > 10 ? integer : null;
        }
    }