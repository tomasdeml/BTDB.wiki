# Welcome to the BTDB wiki!

Currently new development happens in unstable branch, so make sure to check it out.

Look at this beautiful code:

        public interface IPerson
        {
            string Name { get; set; }
            uint Age { get; set; }
        }

        public void InsertPersonAndEnumerateInNextTransaction()
        {
            using (var tr = _db.StartTransaction())
            {
                var p = tr.Insert<IPerson>();
                p.Name = "Bobris";
                p.Age = 35;
                tr.Commit();
            }
            using (var tr = _db.StartTransaction())
            {
                var p = tr.Enumerate<IPerson>().First();
                Assert.AreEqual("Bobris", p.Name);
                Assert.AreEqual(35, p.Age);
            }
        }


If you have any questions, please don't hesitate to ask me.
