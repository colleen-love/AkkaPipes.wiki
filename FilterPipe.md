FilterPipes pass an object along, unchanged, if the object satisfies certain criteria. This particular pipe checks to see if an integer is larger than ten. If so, the integer is passed along. If not, the pipe sends out null.

    public class LargerThan10Pipe extends FilterPipe<Integer> {
        @Override
        public Integer ingest(Integer integer) {
            return integer > 10 ? integer : null;
        }
    }

These can be helpful in creating larger, logic based pipelines. These can also be used to implement recursion, allowing objects to leave the recursive loop if they satisfy certain criteria.