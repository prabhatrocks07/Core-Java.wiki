    public class StreamExample2 {
	private enum Gender { Male, Female }
	
	private static class Person {
		private final String name;
		private final int age;
		private final Gender gender;
		
		public Person(String name, int age, Gender gender) {
			this.name = name;
			this.age = age;
			this.gender = gender;
		}

		public String getName() {
			return name;
		}

		public int getAge() {
			return age;
		}

		public Gender getGender() {
			return gender;
		}

		@Override
		public String toString() {
			return  name + "--" + age + "--" + gender;
		}
		
		
	}
	
	public static void main(String[] args) {
		List<Person> people = createPeople();
		System.out.println("Get in uppercase, the names of all female older than 18");
		
		people.stream().filter(p -> p.getAge() > 18 && p.getGender() == Gender.Female)
					   .map(p -> p.getName().toUpperCase())
		               .forEach(System.out :: println);
		//---------------------------------------------------------------------------
		List<String> names = people.stream()
								   .filter(p -> p.getAge() > 18 && p.getGender() == Gender.Female)
								   .map(p -> p.getName().toUpperCase())
								   //.map(name -> name.toUpperCase())
								   .collect(toList());
		System.out.println(names);
		
		List<String> names2 = people.stream()
				   .filter(p -> p.getAge() > 18 && p.getGender() == Gender.Female)
				   .map(Person :: getName)
				   .map(String :: toUpperCase)
				   .collect(toList());
		System.out.println(names2);
		
		//filter - print all males
		people.stream().filter(p -> p.getGender() == Gender.Male)
		   			   .forEach(System.out :: println);
		
		//map - print all males, but with name in uppercase
		people.stream().filter(p -> p.getGender() == Gender.Male)
		   			   .map(p -> new Person(p.getName().toUpperCase(), p.getAge(), p.getGender()))
		               .forEach(System.out :: println);
		
		//reduce - total age of everybody
		long totalAge = people.stream().map(p -> p.getAge())
		               .reduce(0, (c, e) -> c + e);
		System.out.println("Total Age :: " + totalAge);
		
		//------------------------------------------------------
		totalAge = people.stream()
						 .map(Person :: getAge)
	                     .reduce(0, (c, e) -> c + e);
		System.out.println("Total Age :: " + totalAge);
		
		totalAge = people.stream()
				         .map(Person :: getAge)
                         .reduce(0, Integer :: sum);
		System.out.println("Total Age :: " + totalAge);
		
		totalAge = people.stream()
		                 .mapToInt(Person :: getAge)
                         .sum();
		System.out.println("Total Age :: " + totalAge);
		
		Optional<Person> maxAge = people.stream()
							.max((p1, p2) -> p1.getAge() > p2.getAge() ? 1 : -1);
		System.out.println("Max Age :: " + maxAge);
		
		Optional<Person> minAge = people.stream()
										.min((p1, p2) -> p1.getAge() > p2.getAge() ? 1 : -1);
		System.out.println("Min Age :: " + minAge);
		
		//Count number of non-adult
		Long num = people.stream()
						 .filter(p -> p.getAge() < 18)
						 .count();
		System.out.println("Number of adult : " + num);
		
		//List of all adults
		List<String> names3 = people.stream()
				                    .filter(p -> p.getAge() > 17)
				                    .map(Person :: getName)
				                    .map(String :: toUpperCase)
				                    .collect(
				                    		 () -> new ArrayList<>(), 
				                    		 (list, name) -> list.add(name),
				                    		 (list1, list2) -> list1.addAll(list2)
				                     );
		System.out.println(names3);
		
		List<String> males = people.stream()
								   .filter(p -> p.getGender() == Gender.Male)
								   .map(Person :: getName)
								   .collect(toList());
		System.out.println(males);
		
		Set<String> uniqueMales = people.stream()
				   				   .filter(p -> p.getGender() == Gender.Male)
				   				   .map(Person :: getName)
				                   .collect(toSet());
		System.out.println(uniqueMales);
		
		//Conversion to Map
		Map<String, Person> map = people.stream()
										.collect(toMap(
												p -> p.getName() + " : " + p.getAge(), 
												p -> p));
		System.out.println(map);
		
		Map<String, List<Person>> map1 = people.stream()
										.collect(groupingBy(Person :: getName));
		System.out.println(map1);
		
		//-------------------------------------------------------------------------
		map1.forEach((k, v) -> 
					  System.out.println(k + " : " + v));
		
		// find the first person whose name is four letters but older than 25
		Optional<Person> first = people.stream()
									   .filter(p -> p.getName().length() == 4 && p.getAge() > 25)
									   .findFirst();
		System.out.println(first);
		
		// find the first person whose name is four letters but older than 25
		Optional<Person> first1 = people.stream()
									    .filter(StreamExample2 :: is4Letters)
									    .filter(p -> p.getAge() > 25)
									    .findFirst();
		System.out.println(first1);
		
		Stream.iterate(1, e -> e +1)
	          .filter(e -> e % 2 == 0 )
	          .limit(10)
	          .forEach(System.out :: println);
		
	}

	private static boolean is4Letters(Person p) {
		System.out.println("Called for " + p);
		return p.getName().length() == 4;
	}
   
	public static List<Person> createPeople() {
		return Arrays.asList(
							 new Person("Sara", 20, Gender.Female),
							 new Person("Sara", 22, Gender.Female),
							 new Person("Bob", 20, Gender.Male),
							 new Person("Paula", 32, Gender.Female),
							 new Person("Paul", 32, Gender.Male),
							 new Person("Jack", 2, Gender.Male),
							 new Person("Jack", 72, Gender.Male),
							 new Person("Jill", 12, Gender.Male)
							 );
		
	}
    }